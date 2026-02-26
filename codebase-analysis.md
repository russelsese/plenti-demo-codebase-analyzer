[← Back to README](README.md)

---

# Codebase Analysis — sample-dotnet-core-cqrs-api

> Generated: 2026-02-26

---

## 1. Project Overview

`sample-dotnet-core-cqrs-api` is a reference implementation of a **customer order management REST API** built on .NET Core 3.1. It demonstrates how to structure a production-grade backend using **CQRS**, **Domain-Driven Design (DDD)**, and **Clean Architecture**.

The domain models a simple e-commerce workflow: customers register, browse products, place and manage orders, and trigger payments. The codebase is explicitly a teaching artefact — it is documented in `docs/` with architecture diagrams (`clean_architecture.jpg`, `domain_model_diagram.png`, `projects_dependencies.png`) and the GitHub Actions pipeline (`buildPipeline.yml`) confirms it is kept in a continuously-buildable state.

**Key business problems solved:**
- Customer registration with email-uniqueness enforcement
- Order lifecycle management (place, change, remove) with domain rules (≤2 orders/day; minimum 1 product per order)
- Multi-currency order pricing via foreign-exchange conversion
- Reliable integration event publishing via the Outbox pattern
- Asynchronous internal command scheduling for deferred work (e.g., sending welcome emails)

---

## 2. Solution Structure

**Solution file:** `src/SampleProject.API.sln`

```
sample-dotnet-core-cqrs-api/
├── docs/                            # Architecture diagrams
├── src/
│   ├── SampleProject.API/           # ASP.NET Core web host & controllers
│   ├── SampleProject.Application/   # CQRS commands, queries, handlers, validators
│   ├── SampleProject.Domain/        # Domain model (aggregates, entities, value objects, rules)
│   ├── SampleProject.Infrastructure/# EF Core, Dapper, Autofac modules, Quartz, Outbox
│   └── Tests/
│       ├── SampleProject.IntegrationTests/
│       └── SampleProject.UnitTests/
├── ClearData.sql
├── InitializeDatabase.sql
└── README.md
```

**Project dependency graph (no cycles):**

```
SampleProject.Domain
    ↑
SampleProject.Application   (depends on Domain)
    ↑
SampleProject.Infrastructure (depends on Application + Domain)
    ↑
SampleProject.API            (depends on Infrastructure + Application)
```

| Project | Target Framework | Responsibility |
|---|---|---|
| `SampleProject.Domain` | netcoreapp3.1 | Aggregates, entities, value objects, business rules, domain events, repository *interfaces* |
| `SampleProject.Application` | netcoreapp3.1 | Commands, queries, handlers, FluentValidation validators, DTOs, domain service interfaces |
| `SampleProject.Infrastructure` | netcoreapp3.1 | EF Core `OrdersContext`, Dapper read-side, Autofac DI modules, Quartz scheduler, Outbox, logging decorators |
| `SampleProject.API` | netcoreapp3.1 | ASP.NET Core host, controllers, middleware, Swagger, `Program.cs` / `Startup.cs` |

---

## 3. Architecture Pattern

The application implements **Clean Architecture** (explicit diagram in `docs/clean_architecture.jpg`) combined with **CQRS** and **DDD tactical patterns**.

| Layer | Projects | Allowed dependencies |
|---|---|---|
| Domain | `SampleProject.Domain` | None (pure C#, only MediatR interfaces) |
| Application | `SampleProject.Application` | Domain only |
| Infrastructure | `SampleProject.Infrastructure` | Application + Domain |
| Presentation | `SampleProject.API` | Infrastructure + Application |

The **write path** flows through the domain model (EF Core persists aggregates). The **read path** bypasses the domain and hits the database directly via Dapper and SQL views, giving an independent read model without the overhead of ORM materialisation.

---

## 4. Layer Breakdown

### 4.1 Domain Layer (`SampleProject.Domain`)

**Aggregates & Entities**

| Class | File | Role |
|---|---|---|
| `Customer` | `Customers/Customer.cs` | Aggregate root; owns `Order` child entities |
| `Order` | `Customers/Orders/Order.cs` | Entity; internal to `Customer` aggregate |
| `Payment` | `Payments/Payment.cs` | Aggregate root |
| `Product` | `Products/Product.cs` | Aggregate root |

**Value Objects**

| Class | File | Key fields |
|---|---|---|
| `MoneyValue` | `SharedKernel/MoneyValue.cs` | `decimal Value`, `string Currency`; supports `+` and `*` operators |
| `OrderProduct` | `Customers/Orders/OrderProduct.cs` | Links `ProductId` to an `Order` with a price snapshot |
| `ConversionRate` | `ForeignExchange/ConversionRate.cs` | Currency pair + rate |
| `ProductPrice` | `Products/ProductPrice.cs` | Price for a `Product` at a point in time |

**Typed IDs** — all extend `SeedWork/TypedIdValueBase.cs` (wraps `Guid`):
`CustomerId`, `OrderId`, `ProductId`, `PaymentId`

**Base Classes (`SeedWork/`)**

| Class | Role |
|---|---|
| `Entity` | Holds `List<IDomainEvent>`, exposes `AddDomainEvent()`, `ClearDomainEvents()`, static `CheckRule()` |
| `ValueObject` | Structural equality over all public properties/fields |
| `TypedIdValueBase` | Type-safe `Guid` wrapper with equality |
| `DomainEventBase` | Adds `OccurredOn : DateTime` to every event |
| `BusinessRuleValidationException` | Thrown by `CheckRule()` when a rule is broken |

**Business Rules** (each implements `IBusinessRule`)

| Rule | Location | Enforced by |
|---|---|---|
| `CustomerEmailMustBeUniqueRule` | `Customers/Rules/` | `Customer.CreateRegistered()` |
| `CustomerCannotOrderMoreThan2OrdersOnTheSameDayRule` | `Customers/Rules/` | `Customer.PlaceOrder()` |
| `OrderMustHaveAtLeastOneProductRule` | `Customers/Rules/` | `Order.CreateNew()` |
| `MoneyValueMustHaveCurrencyRule` | `SharedKernel/` | `MoneyValue.Of()` |
| `MoneyValueOperationMustBePerformedOnTheSameCurrencyRule` | `SharedKernel/` | `MoneyValue` operators |

**Domain Events**

| Event | Raised by |
|---|---|
| `CustomerRegisteredEvent` | `Customer` constructor |
| `OrderPlacedEvent` | `Customer.PlaceOrder()` |
| `OrderChangedEvent` | `Customer.ChangeOrder()` |
| `OrderRemovedEvent` | `Customer.RemoveOrder()` |
| `PaymentCreatedEvent` | `Payment` |

**Repository Interfaces** (defined in Domain, implemented in Infrastructure):
- `ICustomerRepository` (`GetByIdAsync`, `AddAsync`)
- `IProductRepository` (`GetByIdAsync`, `GetByIdRangeAsync`)
- `IPaymentRepository` (`GetByIdAsync`, `AddAsync`)

**Design patterns used:** Factory Method (`Customer.CreateRegistered`), Aggregate Root, Value Object, Domain Events, Typed ID, Specification (via `IBusinessRule`).

---

### 4.2 Application Layer (`SampleProject.Application`)

**CQRS Abstractions (`Configuration/`)**

```csharp
// Commands
ICommand : IRequest                  // void commands
ICommand<TResult> : IRequest<TResult>// result-returning commands
ICommandHandler<TCommand>            // implements IRequestHandler<TCommand>
ICommandHandler<TCommand, TResult>

// Queries
IQuery<TResult> : IRequest<TResult>
IQueryHandler<TQuery, TResult>       // implements IRequestHandler<TQuery, TResult>
```

`CommandBase` / `CommandBase<TResult>` assign a new `Guid Id` on construction.
`InternalCommandBase` extends `CommandBase` and marks commands eligible for deferred execution via `ICommandsScheduler`.

**Commands registered**

| Command | Handler | Returns |
|---|---|---|
| `RegisterCustomerCommand` | `RegisterCustomerCommandHandler` | `CustomerDto` |
| `MarkCustomerAsWelcomedCommand` | `MarkCustomerAsWelcomedCommandHandler` | — |
| `PlaceCustomerOrderCommand` | `PlaceCustomerOrderCommandHandler` | `Guid` (OrderId) |
| `ChangeCustomerOrderCommand` | `ChangeCustomerOrderCommandHandler` | — |
| `RemoveCustomerOrderCommand` | `RemoveCustomerOrderCommandHandler` | — |
| `SendEmailAfterPaymentCommand` | `SendEmailAfterPaymentCommandHandler` | — |

**Queries registered**

| Query | Handler | Returns |
|---|---|---|
| `GetCustomerDetailsQuery` | `GetCustomerDetailsQueryHandler` | `CustomerDetailsDto` |
| `GetCustomerOrdersQuery` | `GetCustomerOrdersQueryHandler` | `IEnumerable<OrderDto>` |
| `GetCustomerOrderDetailsQuery` | `GetCustomerOrderDetailsQueryHandler` | `OrderDetailsDto` |

**FluentValidation** — validators live alongside their commands:
- `PlaceCustomerOrderCommandValidator` (validates `PlaceCustomerOrderCommand`)
- `ProductDtoValidator` (validates each `ProductDto` in an order)
- `CommandValidationBehavior<TRequest, TResponse>` (pipeline behaviour) runs all registered validators before the handler.

**Domain Event → Integration Event bridge (`Configuration/DomainEvents/`)**

`IDomainEventNotification<TEventType>` bridges a domain event to MediatR notification publishing. Concrete notifications:
- `CustomerRegisteredNotification` → handled by `CustomerRegisteredNotificationHandler` (schedules `MarkCustomerAsWelcomedCommand`)
- `OrderPlacedNotification` → handled by `OrderPlacedNotificationHandler`
- `PaymentCreatedNotification` → handled by `PaymentCreatedNotificationHandler` (schedules `SendEmailAfterPaymentCommand`)

**Design patterns used:** CQRS, Mediator, Pipeline Behaviour (decorator chain), Notification/Observer.

---

### 4.3 Infrastructure Layer (`SampleProject.Infrastructure`)

**Autofac Modules**

| Module | File | Registers |
|---|---|---|
| `DataAccessModule` | `Database/DataAccessModule.cs` | `OrdersContext`, `SqlConnectionFactory`, repositories |
| `MediatorModule` | `Processing/MediatorModule.cs` | MediatR + all `IRequestHandler<>` implementations (contravariant) |
| `DomainModule` | `Domain/DomainModule.cs` | `ICustomerUniquenessChecker`, `IForeignExchange` |
| `ProcessingModule` | `Processing/ProcessingModule.cs` | `DomainEventsDispatcher`, `CommandsScheduler`, `CommandsExecutor` |
| `LoggingModule` | `Logging/LoggingModule.cs` | `ICommandHandler` decorators |
| `EmailModule` | `Emails/EmailModule.cs` | `IEmailSender` (SMTP stub) |
| `CachingModule` | `Caching/CachingModule.cs` | `ICacheStore` → `MemoryCacheStore` |
| `QuartzModule` | `Quartz/QuartzModule.cs` | `IScheduler`, `JobFactory` |

**EF Core Write Model**

- `OrdersContext : DbContext` (`Database/OrdersContext.cs`) — `DbSet<Customer>`, `DbSet<Product>`, `DbSet<Payment>`, `DbSet<OutboxMessage>`, `DbSet<InternalCommand>`.
- All entity mappings via `IEntityTypeConfiguration<T>` in `Domain/Customers/CustomerEntityTypeConfiguration.cs`, etc.
- `StronglyTypedIdValueConverterSelector` (`SeedWork/`) maps `TypedIdValueBase` subclasses to `Guid` columns automatically.
- `DbSetExtensions.IncludePaths()` provides typed include helpers.

**Dapper Read Model**

- Query handlers use `ISqlConnectionFactory.GetOpenConnection()` and raw SQL against database views (e.g., `orders.v_Customers`).
- No ORM overhead; results are mapped directly into DTO record types.

**Unit of Work** (`Domain/UnitOfWork.cs`):
```
UnitOfWork.CommitAsync()
  → DomainEventsDispatcher.DispatchEventsAsync()
    → collect all tracked Entity domain events
    → MediatR.Publish each event
    → serialize notifications to OutboxMessage rows
  → OrdersContext.SaveChangesAsync()
```

**Command Decorator Chain** (applied by Autofac in `LoggingModule`):

```
LoggingCommandHandlerDecorator
  → UnitOfWorkCommandHandlerDecorator
    → actual ICommandHandler
```

**Outbox Pattern** (`Processing/Outbox/`)

- `OutboxMessage` — serialised domain event notification stored in the same DB transaction as domain changes.
- `ProcessOutboxJob` (Quartz, every 15 s) → `ProcessOutboxCommand` → `ProcessOutboxCommandHandler` deserialises and publishes outstanding messages.
- Guarantees at-least-once delivery of integration events across process restarts.

**Internal Commands** (`Processing/InternalCommands/`)

- `InternalCommand` — future-scheduled commands persisted to the DB.
- `ProcessInternalCommandsJob` (Quartz, every 15 s) → `ProcessInternalCommandsCommand` → `CommandsDispatcher` re-executes them via MediatR.
- Used for `MarkCustomerAsWelcomedCommand` and `SendEmailAfterPaymentCommand`.

**Caching** (`Caching/`)

- `ICacheStore` / `MemoryCacheStore` — simple in-memory cache.
- `ConversionRatesCache` (`Domain/ForeignExchanges/`) wraps `IForeignExchange` with cache-aside logic using `ConversionRatesCacheKey`.

**Design patterns used:** Decorator, Module (Autofac), Repository, Unit of Work, Outbox, Scheduler, Cache-Aside, Factory (Quartz `JobFactory`).

---

### 4.4 API Layer (`SampleProject.API`)

**Controllers**

| Controller | File | Routes |
|---|---|---|
| `CustomersController` | `Customers/CustomersController.cs` | `POST /api/customers` |
| `CustomerOrdersController` | `Orders/CustomerOrdersController.cs` | `GET/POST /api/customers/{customerId}/orders`, `GET/PUT/DELETE /api/customers/{customerId}/orders/{orderId}` |

Both extend `Controller`, are decorated `[ApiController]`, and inject `IMediator` directly — no service layer in between.

**Middleware (`Configuration/`)**

| Class | Role |
|---|---|
| `CorrelationMiddleware` | Generates `Guid` correlation ID, injects as `CorrelationId` request header |
| `ExecutionContextAccessor` | Reads `CorrelationId` header from `IHttpContextAccessor` and exposes it as `IExecutionContextAccessor` |
| `SwaggerExtensions` | Adds Swagger/OpenAPI generation and UI |

**Error Model (`SeedWork/`)**

| Class | HTTP status | Trigger |
|---|---|---|
| `BusinessRuleValidationExceptionProblemDetails` | 422 | `BusinessRuleValidationException` from domain |
| `InvalidCommandProblemDetails` | 400 | `InvalidCommandException` from validation pipeline |

Both use `Hellang.Middleware.ProblemDetails` (RFC 7807).

---

## 5. Entry Points

**`src/SampleProject.API/Program.cs`**
```csharp
public static void Main(string[] args) =>
    CreateWebHostBuilder(args).Build().Run();

public static IWebHostBuilder CreateWebHostBuilder(string[] args) =>
    WebHost.CreateDefaultBuilder(args)
           .UseStartup<Startup>();
```

**`src/SampleProject.API/Startup.cs`**

1. `ConfigureServices` — adds MVC, ProblemDetails, Swagger; sets `ServiceProviderFactory` to `AutofacServiceProviderFactory`.
2. `ConfigureContainer(ContainerBuilder builder)` — calls `ApplicationStartup.Initialize(...)` which registers all Autofac modules.
3. `Configure(IApplicationBuilder app)` — middleware pipeline:
   - `CorrelationMiddleware`
   - `ProblemDetails` (exception → RFC 7807 JSON)
   - `UseRouting` + `UseEndpoints` → controllers
   - Swagger UI
4. Reads `appsettings.json` for `OrdersConnectionString` and `EmailsSettings`.
5. Calls `ApplicationStartup` to start the Quartz scheduler (background jobs for Outbox and InternalCommands).

**`src/SampleProject.Infrastructure/ApplicationStartup.cs`**

Central bootstrapper; constructs the Autofac container and starts Quartz. Called from `Startup.ConfigureContainer`. Also used by integration tests to create an isolated container with a test database.

---

## 6. Routing & API Design

**Convention:** attribute routing on controllers, no conventional routing. Both controllers share the base route prefix `/api/customers`.

| Method | Route | Command / Query dispatched |
|---|---|---|
| `POST` | `/api/customers` | `RegisterCustomerCommand` |
| `GET` | `/api/customers/{customerId}/orders` | `GetCustomerOrdersQuery` |
| `GET` | `/api/customers/{customerId}/orders/{orderId}` | `GetCustomerOrderDetailsQuery` |
| `POST` | `/api/customers/{customerId}/orders` | `PlaceCustomerOrderCommand` |
| `PUT` | `/api/customers/{customerId}/orders/{orderId}` | `ChangeCustomerOrderCommand` |
| `DELETE` | `/api/customers/{customerId}/orders/{orderId}` | `RemoveCustomerOrderCommand` |

Request models (`RegisterCustomerRequest`, `CustomerOrderRequest`) are thin wrappers mapping HTTP body fields to command constructor arguments.

No API versioning is implemented.

Swagger/OpenAPI is enabled via `SwaggerExtensions` and served at the default `/swagger` endpoint.

---

## 7. Security & Authorization

**Authentication / Authorization:** none implemented. The API is fully open — no `[Authorize]` attributes, no JWT/cookie middleware, no role model.

**Correlation ID tracking** serves as the only request identity mechanism:
- `CorrelationMiddleware` stamps each request with a fresh `Guid`.
- `IExecutionContextAccessor` exposes it to downstream components (loggers, command handlers) via `IHttpContextAccessor`.
- Structured log entries include the correlation ID, enabling request tracing.

**Domain-level protection:** business rules (`IBusinessRule`) guard state transitions inside aggregates, but these are not security controls — they enforce domain invariants, not access control.

---

## 8. Configuration Management

**Files**

| File | Purpose |
|---|---|
| `appsettings.json` | Default values: `OrdersConnectionString`, `EmailsSettings.FromAddressEmail`, log levels |
| `appsettings.Development.json` | Development overrides |
| `appsettings.Production.json` | Production overrides |
| `hosting.json` | Kestrel host/port for default environment |
| `hosting.Development.json` | Development host settings |
| `hosting.Production.json` | Production host settings |
| `Properties/launchSettings.json` | IDE launch profiles |

**Key configuration keys**

| Key | Type | Used by |
|---|---|---|
| `OrdersConnectionString` | `string` | `DataAccessModule` → `OrdersContext`, `SqlConnectionFactory` |
| `EmailsSettings.FromAddressEmail` | `string` | `EmailModule` → `EmailSender` |
| `Caching` | object | `CachingModule` |
| Logging `LogLevel` | enum | Serilog setup in `Startup` |

**Secrets management:** no secrets management tooling (Azure Key Vault, AWS Secrets Manager, `dotnet user-secrets`) is wired up. The connection string is expected to be injected via environment-specific `appsettings` files or environment variables at deploy time.

**Environment detection:** standard `IWebHostEnvironment` / `ASPNETCORE_ENVIRONMENT` convention.

---

## 9. Frontend Architecture

No frontend. This repository is a pure REST API backend. Swagger UI (served by `Swashbuckle.AspNetCore`) provides the only browser-facing interface for exploring the API.

---

## 10. Data Access

**Write model — Entity Framework Core**

- `OrdersContext` (`Infrastructure/Database/OrdersContext.cs`) is the single `DbContext`.
- Schema prefix `orders` used for all tables (see `SchemaNames.cs`).
- Entity configurations use `IEntityTypeConfiguration<T>`:
  - `CustomerEntityTypeConfiguration` — maps `Customer` and its owned `Order` + `OrderProduct` collections; defines navigation path constants used by `IncludePaths()`.
  - `PaymentEntityTypeConfiguration`
  - `ProductEntityTypeConfiguration`
  - `InternalCommandEntityTypeConfiguration`
  - `OutboxMessageEntityTypeConfiguration`
- `StronglyTypedIdValueConverterSelector` automatically converts `TypedIdValueBase` subclasses to/from `Guid` without per-property configuration.
- **No EF Core Migrations** are present; the schema is initialised via `InitializeDatabase.sql`.

**Read model — Dapper**

- `ISqlConnectionFactory` / `SqlConnectionFactory` manages open `SqlConnection` instances.
- Query handlers call `connection.QuerySingleAsync<T>()` / `connection.QueryAsync<T>()` with handwritten SQL.
- Read queries target database views (e.g., `orders.v_Customers`) rather than base tables, decoupling the read model from write-side schema details.

**Abstraction boundary:** command handlers depend only on repository interfaces and `IUnitOfWork` (both defined in Domain/Application). Query handlers depend only on `ISqlConnectionFactory` (defined in Application). Neither side leaks EF Core types into the Application or Domain layers.

**Database engine:** Microsoft SQL Server (Dapper + EF Core SQL Server provider; `InitializeDatabase.sql` uses T-SQL syntax).

---

## 11. Key Conventions

**Naming & folder layout**

- One folder per use-case: e.g., `Application/Customers/RegisterCustomer/` contains the command, handler, and request DTO together.
- Commands suffixed `Command`; handlers suffixed `CommandHandler`; queries suffixed `Query`; query handlers suffixed `QueryHandler`.
- Domain event classes suffixed `Event`; MediatR notification wrappers suffixed `Notification`; their handlers suffixed `NotificationHandler`.
- DTOs suffixed `Dto`; API request models suffixed `Request`.
- Autofac modules suffixed `Module`.
- Repository interfaces prefixed `I` and suffixed `Repository`.
- Business rules suffixed `Rule`.

**Adding a new feature checklist**

1. **Domain** — add aggregate method, business rule(s), domain event; update repository interface if needed.
2. **Application** — add `Command`/`Query` + `CommandHandler`/`QueryHandler` in a new use-case subfolder; add `FluentValidation` validator if the command has user input; add `Notification` + `NotificationHandler` if the domain event needs integration-level handling.
3. **Infrastructure** — add repository implementation if a new aggregate; add EF entity type configuration; extend `OrdersContext` with a new `DbSet<>` if needed.
4. **API** — add controller action; add request DTO; map to command/query; register problem-details mapping for any new exception types.

---

## 12. Known Complexity Areas

**`DomainEventsDispatcher` (`Infrastructure/Processing/DomainEventsDispatcher.cs`)**
Performs three distinct operations in a single method: collecting domain events from EF change tracker, publishing them via MediatR, and serialising integration notifications into `OutboxMessage` rows — all before `SaveChangesAsync`. The ordering (publish then persist) means a crash after MediatR publish but before DB commit leaves events in an inconsistent state. The Outbox pattern mitigates this for integration events, but pure in-process MediatR notifications (non-outbox) do not enjoy the same guarantee.

**`CompositionRoot` + `ApplicationStartup`**
`CompositionRoot` (`Infrastructure/CompositionRoot.cs`) is a static service locator used by `CommandsExecutor` and `QueriesExecutor` (both static classes). Static state complicates unit testing and multi-tenant scenarios. Integration tests must carefully manage the static container lifecycle via `TestBase`.

**`UnitOfWorkCommandHandlerDecorator` vs. `UnitOfWorkCommandHandlerWithResultDecorator`**
Two near-identical decorator classes exist because `ICommandHandler<TCommand>` (void) and `ICommandHandler<TCommand, TResult>` (with result) are separate interfaces. Any change to unit-of-work semantics must be duplicated. The same duplication exists in the logging decorators.

**`AllConstructorFinder` (`Infrastructure/Processing/AllConstructorFinder.cs`)**
A custom Autofac `IConstructorFinder` required because Autofac's default finder ignores internal constructors, which some domain entities intentionally use to prevent construction from outside the aggregate. This is a subtle, non-obvious coupling between the DI container configuration and domain encapsulation.

**Foreign exchange + currency conversion in `Customer.PlaceOrder()`**
`Customer.PlaceOrder()` accepts raw `List<ConversionRate>` — the caller (command handler) must pre-fetch rates and pass them in. If rates are stale or missing for the requested currency, the method silently falls back or throws a domain exception. The `ConversionRatesCache` TTL policy (in `ForeignExchange.cs`) is not documented; changing the cache duration has non-obvious pricing side effects.

**`ProcessOutboxCommandHandler` and `ProcessInternalCommandsCommandHandler`**
Both rely on JSON serialisation/deserialisation of command and event types by assembly-qualified name. Adding new command types or renaming existing ones without migrating persisted `OutboxMessage` and `InternalCommand` rows will cause deserialization failures at runtime with no compile-time warning.

**No authentication/authorization layer**
The API is fully open. Any production use would require substantial addition of an auth middleware, `[Authorize]` attributes, and customer-scoping checks in all handlers (e.g., ensuring a customer can only see their own orders).
