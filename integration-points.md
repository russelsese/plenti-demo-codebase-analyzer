[← Back to README](README.md)

---

# Integration Points — sample-dotnet-core-cqrs-api

> Generated: 2026-02-26
> Sources: all `.cs` files under `src/SampleProject.Infrastructure/`, `src/SampleProject.Application/`, `appsettings*.json`

---

## Summary Integration Map

| External System | Direction | Protocol | Owning Layer / Module | Status |
|---|---|---|---|---|
| Microsoft SQL Server | Bidirectional | TDS / ADO.NET | `Infrastructure` — `DataAccessModule`, `SqlConnectionFactory`, `OrdersContext` | **Live** |
| SMTP / Email Service | Outbound | SMTP (abstract) | `Infrastructure` — `EmailModule`, `EmailSender` | **Stub — not implemented** |
| Foreign Exchange Rate API | Outbound | HTTP (abstract) | `Infrastructure` — `ForeignExchange`, `DomainModule` | **Stub — hardcoded mock** |
| Outbox (DB-backed event relay) | Internal | SQL → MediatR | `Infrastructure` — `ProcessingModule`, `ProcessOutboxJob` | **Live** |
| Internal Commands Queue (DB-backed) | Internal | SQL → MediatR | `Infrastructure` — `ProcessingModule`, `ProcessInternalCommandsJob` | **Live** |
| Quartz.NET Scheduler | Internal | In-process | `Infrastructure` — `QuartzModule`, `ApplicationStartup` | **Live** |

> No external message brokers (RabbitMQ, Kafka, Azure Service Bus), no cloud provider SDKs, no HTTP clients, and no external OAuth providers are present.

---

## 1. Microsoft SQL Server — DB (TDS / ADO.NET)

### Purpose
The sole persistent datastore. Serves two distinct purposes within the same database:
1. **Write model** — EF Core `OrdersContext` persists aggregate state for `Customer`, `Product`, `Payment`, `OutboxMessage`, and `InternalCommand`.
2. **Read model** — Dapper executes raw SQL against database views to populate query DTOs without ORM overhead.

### Owned By
- **Write model:** `OrdersContext` (`Infrastructure/Database/OrdersContext.cs`), registered in `DataAccessModule` (`Infrastructure/Database/DataAccessModule.cs`)
- **Read model:** `SqlConnectionFactory` (`Infrastructure/Database/SqlConnectionFactory.cs`) implementing `ISqlConnectionFactory` (`Application/Configuration/Data/ISqlConnectionFactory.cs`)

### Connection Configuration
| Config Key | Location | Value in repo |
|---|---|---|
| `OrdersConnectionString` | `appsettings.json` | `"ConnectionStringToChange"` (placeholder) |

The connection string is passed into `DataAccessModule` via `ApplicationStartup.Initialize(connectionString, ...)` and forwarded to both `SqlConnectionFactory` and `DbContextOptionsBuilder.UseSqlServer(...)`. No environment-specific overrides exist for this key in `appsettings.Development.json` or `appsettings.Production.json`.

### Schema Structure
| Schema | Tables | Managed by |
|---|---|---|
| `orders` | Customer entities, Orders, Products, Payments | EF Core (`IEntityTypeConfiguration<T>`) |
| `app` | `OutboxMessages`, `InternalCommands` | EF Core (`OutboxMessageEntityTypeConfiguration`, `InternalCommandEntityTypeConfiguration`) |

Read queries target a **database view** `orders.v_Customers` (referenced in `GetCustomerDetailsQueryHandler`). The full schema is initialised via hand-authored `InitializeDatabase.sql`; no EF Core migrations are used.

### Write Model — EF Core Operations

| Operation | Class | Method |
|---|---|---|
| Add customer | `CustomerRepository` | `AddAsync(Customer)` |
| Load customer with orders | `CustomerRepository` | `GetByIdAsync(CustomerId)` — EF `SingleAsync` with `IncludePaths` |
| Add product | `ProductRepository` | `AddAsync(Product)` |
| Get product by ID | `ProductRepository` | `GetByIdAsync(ProductId)` |
| Get products by ID range | `ProductRepository` | `GetByIdRangeAsync(IEnumerable<ProductId>)` |
| Add payment | `PaymentRepository` | `AddAsync(Payment)` |
| Get payment | `PaymentRepository` | `GetByIdAsync(PaymentId)` |
| Persist outbox messages | `DomainEventsDispatcher` | `_ordersContext.OutboxMessages.Add(outboxMessage)` |
| Persist internal commands | `CommandsScheduler` | INSERT via Dapper |
| Save all changes | `UnitOfWork` | `_context.SaveChangesAsync(cancellationToken)` |

### Read Model — Dapper Queries

| Handler | SQL Target | Columns selected |
|---|---|---|
| `GetCustomerDetailsQueryHandler` | `orders.v_Customers` | `Id`, `Name`, `Email`, `WelcomeEmailWasSent` |
| `GetCustomerOrdersQueryHandler` | (raw table/view) | Order list fields |
| `GetCustomerOrderDetailsQueryHandler` | (raw table/view) | Order detail fields |
| `ProcessOutboxCommandHandler` | `[app].[OutboxMessages]` | `Id`, `Type`, `Data` WHERE `ProcessedDate IS NULL` |
| `ProcessInternalCommandsCommandHandler` | `[app].[InternalCommands]` | `Type`, `Data` WHERE `ProcessedDate IS NULL` |
| `CommandsScheduler.EnqueueAsync()` | `[app].[InternalCommands]` | INSERT `Id`, `EnqueueDate`, `Type`, `Data` |

### Authentication
Windows Integrated Security or SQL Server authentication — determined entirely by the `OrdersConnectionString` value. No credentials are hardcoded in source.

### Error Handling
- EF Core and Dapper throw exceptions on connection failure or query errors — **no retry logic, no circuit breaker, no timeout configuration** is present anywhere in the data access layer.
- `SqlConnectionFactory` holds a single `IDbConnection` instance per lifetime scope. If the connection drops mid-request it is re-opened on the next `GetOpenConnection()` call.

### Callers
All write-side command handlers → `ICustomerRepository` / `IProductRepository` / `IPaymentRepository` → `OrdersContext`
All read-side query handlers → `ISqlConnectionFactory` → `SqlConnection` + Dapper

---

## 2. SMTP / Email Service — Outbound (STUB)

### Purpose
Sends transactional emails to customers. Currently wired to support one scenario: sending a payment confirmation email after a `Payment` is created. A welcome email flow is also modelled but delegates to `MarkCustomerAsWelcomedCommand` without actually calling the email sender.

### Owned By
- **Interface:** `IEmailSender` (`Application/Configuration/Emails/IEmailSender.cs`)
- **Implementation:** `EmailSender` (`Infrastructure/Emails/EmailSender.cs`)
- **Module:** `EmailModule` (`Infrastructure/Emails/EmailModule.cs`)
- **Settings:** `EmailsSettings` (`Application/Configuration/Emails/EmailsSettings.cs`)

### Interface & Request Model

```csharp
// IEmailSender.cs
Task SendEmailAsync(EmailMessage message);

// EmailMessage.cs (struct)
string From { get; }
string To { get; }
string Content { get; }
```

### Endpoint / Operations
**None configured.** The `EmailSender.SendEmailAsync()` implementation body is:
```csharp
// Integration with email service.
return;
```
No SMTP host, port, credentials, or email library (MailKit, SendGrid SDK, etc.) is present. This is an explicit placeholder for a real implementation.

### Configuration
| Config Key | Location | Value |
|---|---|---|
| `EmailsSettings.FromAddressEmail` | `appsettings.json` | `"from@mail.com"` |

The `EmailsSettings` instance is registered in the Autofac container by `EmailModule` and can be injected into a real `EmailSender` implementation.

### Authentication
Not implemented — no credentials configured or referenced.

### Callers
| Caller | Trigger |
|---|---|
| `SendEmailAfterPaymentCommandHandler` (`Application/Payments/SendEmailAfterPayment/`) | Invoked when `SendEmailAfterPaymentCommand` is dispatched by `PaymentCreatedNotificationHandler` |

### Known Risks
1. **Stub in production path.** `EmailSender` always returns without doing anything. Any real deployment must provide a concrete implementation before payments trigger any notification.
2. **Hardcoded addresses in handler.** `SendEmailAfterPaymentCommandHandler.Handle()` constructs the `EmailMessage` with literal strings `"from@email.com"` and `"to@email.com"` rather than using `EmailsSettings.FromAddressEmail` or a customer email address from the `Payment`/`Customer` aggregate.
3. **`EmailModule` accepts an `IEmailSender` override.** In integration tests, a substitute can be injected via `ApplicationStartup.Initialize(..., emailSender: mockSender, ...)` — good testability.

---

## 3. Foreign Exchange Rate API — Outbound (STUB)

### Purpose
Fetches currency conversion rates (e.g., USD → EUR) used when `Customer.PlaceOrder()` converts order values to a common currency. The design anticipates an HTTP call to a live rate provider.

### Owned By
- **Interface:** `IForeignExchange` (`Domain/ForeignExchange/IForeignExchange.cs`)
- **Implementation:** `ForeignExchange` (`Infrastructure/Domain/ForeignExchanges/ForeignExchange.cs`)
- **Cache wrapper:** `ConversionRatesCache` (`Infrastructure/Domain/ForeignExchanges/ConversionRatesCache.cs`)
- **Cache key:** `ConversionRatesCacheKey` (`Infrastructure/Domain/ForeignExchanges/ConversionRatesCacheKey.cs`)

### Interface

```csharp
// IForeignExchange.cs
List<ConversionRate> GetConversionRates();

// ConversionRate.cs (Value Object)
string From { get; }
string To { get; }
decimal Rate { get; }
```

### Implementation Detail

```csharp
// ForeignExchange.cs
private static List<ConversionRate> GetConversionRatesFromExternalApi()
{
    // Communication with external API. Here is only mock.
    return new List<ConversionRate>
    {
        new ConversionRate("USD", "EUR", (decimal)0.88),
        new ConversionRate("EUR", "USD", (decimal)1.13)
    };
}
```

The method is `private static` — it cannot be overridden or injected. The only variation point is replacing the entire `IForeignExchange` binding in `DomainModule`.

### Caching Strategy
- Cache-aside pattern via `ICacheStore` (`MemoryCacheStore`).
- Cache key: `ConversionRatesCacheKey`.
- TTL: `DateTime.Now.Date.AddDays(1)` — rates expire at midnight each day.
- If cache miss → calls `GetConversionRatesFromExternalApi()` → stores result → returns.

### Configuration
None. No API URL, API key, or provider name is present in any configuration file.

### Authentication
Not implemented.

### Callers
`PlaceCustomerOrderCommandHandler` (`Application/Orders/PlaceCustomerOrder/`) calls `IForeignExchange.GetConversionRates()` to pass rates into `Customer.PlaceOrder()`.

### Known Risks
1. **Hardcoded rates.** USD/EUR = 0.88, EUR/USD = 1.13 are hardcoded constants. All orders will use stale rates regardless of real market conditions.
2. **No HTTP client wired.** There is no `HttpClient`, no base URL config, and no provider SDK. A real integration requires replacing `ForeignExchange` entirely.
3. **`private static` internal method** prevents partial overrides — a full class replacement via DI is the only path to a real implementation.

---

## 4. Outbox — DB-Backed Integration Event Relay (Internal)

### Purpose
Implements the **Transactional Outbox pattern** to guarantee at-least-once delivery of integration events to downstream MediatR notification handlers. When a domain event occurs, its corresponding `IDomainEventNotification` is serialised and stored in the same SQL Server transaction as the aggregate state change. A Quartz job later reads and republishes these messages.

This decouples domain event publishing from the request lifecycle and survives process crashes between aggregate commit and event dispatch.

### Owned By
- **Message model:** `OutboxMessage` (`Infrastructure/Processing/Outbox/OutboxMessage.cs`)
- **Writer:** `DomainEventsDispatcher` (`Infrastructure/Processing/DomainEventsDispatcher.cs`)
- **Scheduler job:** `ProcessOutboxJob` (`Infrastructure/Processing/Outbox/ProcessOutboxJob.cs`)
- **Command:** `ProcessOutboxCommand` (`Infrastructure/Processing/Outbox/ProcessOutboxCommand.cs`)
- **Handler:** `ProcessOutboxCommandHandler` (`Infrastructure/Processing/Outbox/ProcessOutboxCommandHandler.cs`)

### Outbox Write Path

`UnitOfWork.CommitAsync()` calls `DomainEventsDispatcher.DispatchEventsAsync()` which:
1. Scans `OrdersContext.ChangeTracker` for `Entity` instances with pending `DomainEvents`.
2. For each domain event, resolves the matching `IDomainEventNotification<TEvent>` from the Autofac container (optional — if no notification type registered, skipped).
3. Publishes all domain events via `IMediator.Publish()` (in-process, before DB commit).
4. Serialises each `IDomainEventNotification` to JSON (`JsonConvert.SerializeObject`) and writes an `OutboxMessage` row to `_ordersContext.OutboxMessages`.
5. `OrdersContext.SaveChangesAsync()` commits both aggregate state and outbox rows atomically.

`OutboxMessage` fields: `Id (Guid)`, `OccurredOn (DateTime)`, `Type (string — assembly-qualified name)`, `Data (string — JSON)`, `ProcessedDate (DateTime?)`.

### Outbox Read / Dispatch Path

`ProcessOutboxJob` (Quartz `IJob`, `[DisallowConcurrentExecution]`) fires every 15 seconds via cron `0/15 * * ? * *`.

`ProcessOutboxCommandHandler.Handle()`:
1. Queries `[app].[OutboxMessages] WHERE ProcessedDate IS NULL` via Dapper.
2. For each message, resolves the CLR type by calling `Assemblies.Application.GetType(message.Type)`.
3. Deserialises JSON to `IDomainEventNotification` via `JsonConvert.DeserializeObject(message.Data, type)`.
4. Publishes via `IMediator.Publish(request)`.
5. Updates `ProcessedDate = UTC now` via Dapper `UPDATE`.

### Notifications Currently Stored in Outbox

| Domain Event | Notification Type | Notification Handler |
|---|---|---|
| `CustomerRegisteredEvent` | `CustomerRegisteredNotification` | `CustomerRegisteredNotificationHandler` → schedules `MarkCustomerAsWelcomedCommand` |
| `OrderPlacedEvent` | `OrderPlacedNotification` | `OrderPlacedNotificationHandler` |
| `PaymentCreatedEvent` | `PaymentCreatedNotification` | `PaymentCreatedNotificationHandler` → schedules `SendEmailAfterPaymentCommand` |

### Error Handling
- **No retry logic.** If `IMediator.Publish()` throws inside `ProcessOutboxCommandHandler`, the exception propagates to Quartz which logs it and reschedules on the next trigger. The `ProcessedDate` is not updated, so the message is retried on the next 15-second tick — providing at-least-once delivery.
- **No dead-letter queue.** A permanently failing message will be retried indefinitely with no alert or quarantine.
- **No ordering guarantee.** All unprocessed messages are fetched in a single query with no ORDER BY clause; delivery order is undefined.

### Known Risks
1. **Type name coupling.** Message type stored as `Type = notification.GetType().FullName`. Renaming or moving any `IDomainEventNotification` class breaks deserialization of persisted rows with no compile-time error.
2. **In-process publish before commit.** `DispatchEventsAsync()` calls `_mediator.Publish(domainEvent)` for in-process handlers *before* `SaveChangesAsync`. If the process crashes after in-process publish but before DB commit, in-process state may diverge from persisted state. Only the outbox rows (which are also uncommitted at that point) guarantee the integration event.
3. **`Assemblies.Application` reference.** Type resolution uses `Assemblies.Application` — a static reference to the Application assembly. A change in assembly structure silently breaks deserialization.

---

## 5. Internal Commands Queue — DB-Backed Deferred Command Execution (Internal)

### Purpose
Provides **reliable deferred command execution**. When a notification handler needs to schedule work for later (e.g., send a welcome email after registration, send a payment confirmation after payment), it enqueues an `ICommand` as a serialised row in `[app].[InternalCommands]`. A Quartz job picks up and executes pending commands asynchronously.

This avoids executing side-effect commands (email, domain state update) synchronously in the notification handler, and survives process restarts.

### Owned By
- **Enqueuer interface:** `ICommandsScheduler` (`Application/Configuration/Processing/ICommandsScheduler.cs`)
- **Enqueuer implementation:** `CommandsScheduler` (`Infrastructure/Processing/CommandsScheduler.cs`)
- **Dispatcher:** `CommandsDispatcher` (`Infrastructure/Processing/InternalCommands/CommandsDispatcher.cs`)
- **Command model:** `InternalCommand` (`Infrastructure/Processing/InternalCommands/InternalCommand.cs`)
- **Scheduler job:** `ProcessInternalCommandsJob` (`Infrastructure/Processing/InternalCommands/ProcessInternalCommandsJob.cs`)
- **Command:** `ProcessInternalCommandsCommand` (`Infrastructure/Processing/InternalCommands/ProcessInternalCommandsCommand.cs`)
- **Handler:** `ProcessInternalCommandsCommandHandler` (`Infrastructure/Processing/InternalCommands/ProcessInternalCommandsCommandHandler.cs`)

### Enqueue Path

`CommandsScheduler.EnqueueAsync<T>(ICommand<T> command)`:
1. Opens SQL connection via `ISqlConnectionFactory`.
2. Executes INSERT via Dapper: `INSERT INTO [app].[InternalCommands] ([Id], [EnqueueDate], [Type], [Data])`.
3. `Type` = `command.GetType().FullName`; `Data` = `JsonConvert.SerializeObject(command)`.

### Dequeue / Execute Path

`ProcessInternalCommandsJob` fires every 15 seconds (cron `0/15 * * ? * *`), triggering `ProcessInternalCommandsCommandHandler.Handle()`:
1. SELECT `Type`, `Data` FROM `[app].[InternalCommands]` WHERE `ProcessedDate IS NULL`.
2. For each row: resolve CLR type via `Assemblies.Application.GetType(internalCommand.Type)`.
3. Deserialise via `JsonConvert.DeserializeObject(internalCommand.Data, type)`.
4. Dispatch via `CommandsExecutor.Execute(commandToProcess)` (static, resolves a new Autofac lifetime scope).

`CommandsDispatcher.DispatchCommandAsync(Guid id)` is an alternative path (used for individual dispatch by ID) that fetches the command from `_ordersContext.InternalCommands` via EF and calls `_mediator.Send(command)`.

`InternalCommand.ProcessedDate` is set to `DateTime.UtcNow` inside `CommandsDispatcher.DispatchCommandAsync()` but **not** inside `ProcessInternalCommandsCommandHandler` — the handler does not mark rows as processed after execution. This appears to be a bug: commands will be re-fetched and re-executed on every subsequent poll.

### Commands Currently Enqueued as Internal Commands

| Notification Handler | Command Enqueued | Triggered by |
|---|---|---|
| `CustomerRegisteredNotificationHandler` | `MarkCustomerAsWelcomedCommand` | `CustomerRegisteredEvent` via Outbox |
| `PaymentCreatedNotificationHandler` | `SendEmailAfterPaymentCommand` | `PaymentCreatedEvent` via Outbox |

### Error Handling
- No try/catch in `ProcessInternalCommandsCommandHandler` — exceptions from `CommandsExecutor.Execute()` propagate to Quartz for logging and rescheduling.
- Commands that fail permanently will be retried indefinitely (no dead-letter, no max-retry count).

### Known Risks
1. **Missing `ProcessedDate` update in `ProcessInternalCommandsCommandHandler`.** The handler selects `WHERE ProcessedDate IS NULL` but never writes `ProcessedDate`. Commands are therefore re-executed on every Quartz tick until manually deleted or until `CommandsDispatcher.DispatchCommandAsync()` is called with the command ID. This is a correctness bug that could cause duplicate side effects (duplicate emails, etc.).
2. **Type name coupling** — same risk as Outbox: renaming command classes breaks deserialization of persisted rows.
3. **`CommandsExecutor` is static** — uses `CompositionRoot.BeginLifetimeScope()`, which depends on the static Autofac container set up during `ApplicationStartup`. If the Quartz container and the request container differ (they are constructed separately in `StartQuartz`), injected dependencies may behave differently.

---

## 6. Quartz.NET Scheduler — In-Process Job Scheduler (Internal)

### Purpose
Runs two recurring background jobs that implement the Outbox and Internal Commands processing loops. The scheduler is the only trigger for these integrations; without it running, events and deferred commands never execute.

### Owned By
- **Module:** `QuartzModule` (`Infrastructure/Quartz/QuartzModule.cs`)
- **Job factory:** `JobFactory` (`Infrastructure/Quartz/JobFactory.cs`)
- **Startup wiring:** `ApplicationStartup.StartQuartz()` (`Infrastructure/ApplicationStartup.cs`)

### Scheduler Configuration

| Property | Value |
|---|---|
| Scheduler implementation | `StdSchedulerFactory` (Quartz default, in-memory) |
| Job store | In-memory (no Quartz JDBC/SQL persistence) |
| Job 1 | `ProcessOutboxJob` |
| Job 2 | `ProcessInternalCommandsJob` |
| Cron for both | `0/15 * * ? * *` — fires every 15 seconds |
| Concurrency | Both jobs decorated `[DisallowConcurrentExecution]` |

The `JobFactory` creates Quartz `IJob` instances from the Autofac container, enabling DI inside jobs. A **separate Autofac container** is built for the Quartz scheduler in `StartQuartz()` (with its own `DataAccessModule`, `MediatorModule`, etc.) independent of the main request container.

### Lifecycle
`ApplicationStartup.StartQuartz()` is called synchronously during `Startup.ConfigureContainer()`. If `runQuartz = false` (integration test mode), the scheduler is not started.

### Error Handling
Quartz catches exceptions thrown by `IJob.Execute()` and logs them. No custom `IJobListener` or retry policy is configured — failed jobs are re-attempted on the next scheduled trigger.

### Known Risks
1. **In-memory job store.** If the process restarts, Quartz loses all in-flight job state. Because both jobs operate on database rows (`ProcessedDate IS NULL`), correctness is maintained across restarts — but any job currently executing at crash time will be abandoned until the next trigger fires.
2. **Separate Quartz container.** The `StartQuartz()` method builds a second Autofac container independently of `CreateAutofacServiceProvider()`. Any module registration inconsistency between the two containers (e.g., one registers a new service the other misses) will cause silent failures in background job execution only, not in request handling.
3. **No monitoring.** No Quartz management API, no health-check endpoint, no alerting on job failures.

---

## 7. MediatR In-Process Mediator (Internal)

### Purpose
Acts as the internal message bus connecting controllers → commands → handlers, and domain events → notification handlers. While not an external integration, it is the backbone that wires together all the integration flows above.

### Owned By
`MediatorModule` (`Infrastructure/Processing/MediatorModule.cs`) — registers all `IRequestHandler<>` and `INotificationHandler<>` implementations via Autofac assembly scanning with contravariant registration.

### Key Dispatch Points

| Dispatcher | Called from | Dispatches |
|---|---|---|
| `IMediator.Send(command)` | Controllers via `CustomersController`, `CustomerOrdersController` | `ICommand` / `IQuery` to registered handlers |
| `IMediator.Publish(domainEvent)` | `DomainEventsDispatcher.DispatchEventsAsync()` | In-process domain event handlers |
| `IMediator.Publish(notification)` | `ProcessOutboxCommandHandler` | Integration notification handlers (from Outbox) |
| `IMediator.Send(command)` | `CommandsDispatcher.DispatchCommandAsync()` | Internal commands (from InternalCommands table) |
| `CommandsExecutor.Execute(command)` | `ProcessInternalCommandsCommandHandler` | Internal commands via new Autofac scope |

### Pipeline Behaviours
1. `CommandValidationBehavior<TRequest, TResponse>` — runs all registered FluentValidation validators before the handler; throws `InvalidCommandException` on failure.
2. `UnitOfWorkCommandHandlerDecorator<T>` / `UnitOfWorkCommandHandlerWithResultDecorator<T, R>` — wraps handler execution in `IUnitOfWork.CommitAsync()`.
3. `LoggingCommandHandlerDecorator<T>` / `LoggingCommandHandlerWithResultDecorator<T, R>` — logs start/end of command execution with correlation ID.

---

## Cross-Cutting Risks

| Risk | Location | Severity |
|---|---|---|
| No retry or circuit breaker on SQL Server calls | `SqlConnectionFactory`, all Dapper calls | High — transient DB failures fail the entire request |
| `OrdersConnectionString` placeholder value in repo | `appsettings.json` | High — will fail immediately on any deployment without environment override |
| `EmailSender` is a no-op stub | `Infrastructure/Emails/EmailSender.cs` | High — all email notifications silently dropped |
| Hardcoded email addresses in `SendEmailAfterPaymentCommandHandler` | `Application/Payments/SendEmailAfterPayment/` | Medium — ignores `EmailsSettings.FromAddressEmail`; sends to hardcoded `"to@email.com"` |
| `ProcessInternalCommandsCommandHandler` does not mark commands as processed | `Infrastructure/Processing/InternalCommands/` | High — correctness bug causing unbounded command re-execution |
| Type-name-based serialization for Outbox and InternalCommands | `DomainEventsDispatcher`, `CommandsScheduler`, `ProcessOutboxCommandHandler`, `ProcessInternalCommandsCommandHandler` | Medium — refactoring (rename/move) breaks persisted row deserialization with no compile-time warning |
| Hardcoded FX rates | `Infrastructure/Domain/ForeignExchanges/ForeignExchange.cs` | Medium — all multi-currency orders use static 0.88/1.13 rates |
| No dead-letter queue for failed Outbox or InternalCommands | Quartz jobs | Medium — permanently failing messages/commands retry forever |
| Separate Autofac containers for Quartz vs. request pipeline | `ApplicationStartup.StartQuartz()` | Medium — divergent DI registrations are not caught at startup |
| No health-check or observability on background jobs | Quartz, Outbox, InternalCommands | Low-Medium — no visibility into processing lag or failure rates |
