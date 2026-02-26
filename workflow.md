[← Back to README](README.md)

---

# Workflow Analysis — sample-dotnet-core-cqrs-api

> Generated: 2026-02-26

---

## Diagrams Index

| # | Diagram | Section |
|---|---|---|
| 1 | [Request Lifecycle](#request-lifecycle) | HTTP pipeline through all decorator layers |
| 2 | [Customer Registration](#workflow-1-customer-registration--onboarding) | POST /api/customers end-to-end |
| 3 | [Place Order](#workflow-2-place-customer-order-core-domain-1) | POST /api/customers/{id}/orders with business rules |
| 4 | [Change / Remove Order](#workflow-3-change--remove-order-core-domain-2) | PUT and DELETE order operations |
| 5 | [Query Orders & Details](#workflow-4-data-viewing--query-workflows) | GET order list and order details |
| 6 | [Outbox Processing](#workflow-5-outbox-background-processor) | Quartz job dispatching integration events |
| 7 | [Internal Commands](#workflow-6-internal-commands-background-processor) | Quartz job executing deferred commands |
| 8 | [Payment & Email Notification](#workflow-7-payment-creation--email-notification) | Full async chain: order → payment → email |

> **View diagrams in high resolution:** Paste any Mermaid source block below into the
> [Mermaid Sequence Viewer](https://russelsese.github.io/mermaid-sequence-viewer/) to render an interactive, zoomable SVG.

---

## Request Lifecycle

Every HTTP request processed by the API passes through the following staged pipeline before reaching a command or query handler.

### Pipeline Stages

| Stage | Class / File | Concern |
|---|---|---|
| 1. Kestrel receive | `Program.cs` → `WebHost.CreateDefaultBuilder` | TCP/HTTP accept |
| 2. CorrelationMiddleware | `API/Configuration/CorrelationMiddleware.cs` | Generate `Guid` CorrelationId; inject as `CorrelationId` request header |
| 3. ProblemDetails middleware | `Startup.Configure` → `app.UseProblemDetails()` (non-dev) / `UseDeveloperExceptionPage()` (dev) | Catch unhandled exceptions → RFC 7807 JSON |
| 4. Routing | `app.UseRouting()` | Match URL to controller action |
| 5. Controller dispatch | `CustomersController` / `CustomerOrdersController` | Deserialise request body; call `IMediator.Send()` |
| 6. CommandValidationBehavior | `Application/Configuration/Validation/CommandValidationBehavior.cs` | Run all `IValidator<TCommand>` registered for the command type; throw `InvalidCommandException` if any errors |
| 7. LoggingCommandHandlerDecorator | `Infrastructure/Logging/LoggingCommandHandlerDecorator.cs` | Log command start/end with `CorrelationId` and `Command.Id` via Serilog `LogContext` |
| 8. UnitOfWorkCommandHandlerDecorator | `Infrastructure/Processing/UnitOfWorkCommandHandlerDecorator.cs` | Execute handler; then call `IUnitOfWork.CommitAsync()` which dispatches domain events and persists via EF Core |
| 9. Handler | e.g. `RegisterCustomerCommandHandler`, `PlaceCustomerOrderCommandHandler` | Business logic; domain model operations |
| 10. UnitOfWork.CommitAsync | `Infrastructure/Domain/UnitOfWork.cs` | `DomainEventsDispatcher.DispatchEventsAsync()` then `OrdersContext.SaveChangesAsync()` |
| 11. DomainEventsDispatcher | `Infrastructure/Processing/DomainEventsDispatcher.cs` | Publish in-process domain events via MediatR; serialise integration notifications to `OutboxMessage` rows |
| 12. Response assembly | Controller action | Return `Created()`, `Ok()`, or DTO |

**Error mapping** (configured in `Startup.ConfigureServices`):

| Exception | HTTP Status | Problem Details Type |
|---|---|---|
| `InvalidCommandException` | 400 Bad Request | `InvalidCommandProblemDetails` |
| `BusinessRuleValidationException` | 409 Conflict | `BusinessRuleValidationExceptionProblemDetails` |
| Any other | 500 (dev: stack trace; prod: generic) | — |

### Diagram

![Request Lifecycle](images/request-lifecycle.png)

```mermaid
sequenceDiagram
    participant Client
    participant CorrelationMW as CorrelationMiddleware
    participant ProblemDetails as ProblemDetails MW
    participant Controller
    participant Mediator as IMediator
    participant Validation as CommandValidationBehavior
    participant Logger as LoggingDecorator
    participant UoWDec as UnitOfWorkDecorator
    participant Handler
    participant UoW as UnitOfWork
    participant DED as DomainEventsDispatcher
    participant DB as SQL Server

    Client->>CorrelationMW: HTTP Request
    CorrelationMW->>CorrelationMW: Generate Guid CorrelationId
    CorrelationMW->>CorrelationMW: Inject CorrelationId header
    CorrelationMW->>ProblemDetails: next()

    ProblemDetails->>Controller: next()
    Controller->>Mediator: mediator.Send(command)

    Mediator->>Validation: IPipelineBehavior.Handle()
    alt Validation fails
        Validation-->>ProblemDetails: throw InvalidCommandException
        ProblemDetails-->>Client: 400 Bad Request (RFC 7807 JSON)
    end
    Validation->>Logger: next()

    Logger->>Logger: Log "Executing command {Command}" + CorrelationId
    Logger->>UoWDec: next()

    UoWDec->>Handler: Handle(command)
    Handler->>DB: Repository / Dapper operations
    DB-->>Handler: result

    alt Business rule violated
        Handler-->>ProblemDetails: throw BusinessRuleValidationException
        ProblemDetails-->>Client: 409 Conflict (RFC 7807 JSON)
    end

    Handler-->>UoWDec: result

    UoWDec->>UoW: CommitAsync()
    UoW->>DED: DispatchEventsAsync()
    DED->>DED: Collect domain events from ChangeTracker
    DED->>Mediator: Publish(domainEvent) [in-process]
    DED->>DB: INSERT OutboxMessages (per notification)
    UoW->>DB: SaveChangesAsync()
    DB-->>UoW: ok

    UoWDec-->>Logger: result
    Logger->>Logger: Log "Command processed successful"
    Logger-->>Mediator: result
    Mediator-->>Controller: result
    Controller-->>Client: HTTP Response (201/200/OK)
```

---

## Workflow 1: Customer Registration & Onboarding

### Trigger
`POST /api/customers` with JSON body `{ "email": "...", "name": "..." }`.

### Entry Point
`CustomersController.RegisterCustomer()` — `API/Customers/CustomersController.cs:27`

```csharp
public async Task<IActionResult> RegisterCustomer([FromBody] RegisterCustomerRequest request)
{
    var customer = await _mediator.Send(new RegisterCustomerCommand(request.Email, request.Name));
    return Created(string.Empty, customer);
}
```

### Business Logic
1. `RegisterCustomerCommandHandler.Handle()` (`Application/Customers/RegisterCustomer/RegisterCustomerCommandHandler.cs`)
2. Calls `Customer.CreateRegistered(email, name, customerUniquenessChecker)` (`Domain/Customers/Customer.cs:41`)
3. `CustomerEmailMustBeUniqueRule.IsBroken()` is evaluated — checks DB for existing email via `CustomerUniquenessChecker` (`Application/Customers/DomainServices/CustomerUniquenessChecker.cs`)
4. If unique: new `Customer` entity is constructed, `CustomerRegisteredEvent` is added to domain events
5. No FluentValidation validator is registered for `RegisterCustomerCommand` — all validation is in the domain rule

### Data Access
| Operation | Class | SQL / EF |
|---|---|---|
| Check email uniqueness | `CustomerUniquenessChecker.IsUnique()` | `SELECT TOP 1 1 FROM [orders].[Customers] WHERE Email=@Email` (Dapper) |
| Persist new customer | `CustomerRepository.AddAsync()` | `_context.Customers.AddAsync(customer)` (EF Core track) |
| Commit + dispatch events | `UnitOfWork.CommitAsync()` | `SaveChangesAsync()` — commits Customer row + OutboxMessage row atomically |

### External Calls
None during the synchronous request. The welcome email flow is deferred to the Outbox + InternalCommands pipeline.

### Response / Output
`201 Created` with body `{ "id": "<guid>" }` (`CustomerDto`).

### Key Files (in traversal order)
1. `API/Customers/CustomersController.cs`
2. `Application/Customers/RegisterCustomer/RegisterCustomerCommand.cs`
3. `Application/Customers/RegisterCustomer/RegisterCustomerCommandHandler.cs`
4. `Application/Customers/DomainServices/CustomerUniquenessChecker.cs`
5. `Domain/Customers/Customer.cs`
6. `Domain/Customers/Rules/CustomerEmailMustBeUniqueRule.cs`
7. `Infrastructure/Domain/Customers/CustomerRepository.cs`
8. `Infrastructure/Domain/UnitOfWork.cs`
9. `Infrastructure/Processing/DomainEventsDispatcher.cs`

### Error Paths
| Condition | Exception | HTTP Response |
|---|---|---|
| Email already registered | `BusinessRuleValidationException("CustomerEmailMustBeUniqueRule")` | 409 Conflict |
| DB unavailable | `SqlException` (uncaught) | 500 Internal Server Error |

### Diagram

![Customer Registration](images/customer-registration.png)

```mermaid
sequenceDiagram
    participant Client
    participant Controller as CustomersController
    participant Mediator as IMediator
    participant Handler as RegisterCustomerCommandHandler
    participant Checker as CustomerUniquenessChecker
    participant Customer as Customer (Aggregate)
    participant Repo as CustomerRepository
    participant UoW as UnitOfWork
    participant DED as DomainEventsDispatcher
    participant Scheduler as CommandsScheduler
    participant DB as SQL Server (orders.Customers)

    Client->>Controller: POST /api/customers {email, name}
    Controller->>Mediator: Send(RegisterCustomerCommand)

    Note over Mediator: CommandValidationBehavior (no validator registered for this command)

    Mediator->>Handler: Handle(RegisterCustomerCommand)
    Handler->>Checker: IsUnique(email)
    Checker->>DB: SELECT TOP 1 FROM orders.Customers WHERE Email=@Email
    DB-->>Checker: result

    alt Email already exists
        Checker-->>Customer: IsBroken() = true
        Customer-->>Handler: throw BusinessRuleValidationException
        Handler-->>Client: 409 Conflict
    end

    Handler->>Customer: Customer.CreateRegistered(email, name, checker)
    Customer->>Customer: AddDomainEvent(CustomerRegisteredEvent)
    Customer-->>Handler: new Customer instance

    Handler->>Repo: AddAsync(customer)
    Repo->>DB: EF Core track Customer entity

    Handler->>UoW: CommitAsync()
    UoW->>DED: DispatchEventsAsync()
    DED->>Mediator: Publish(CustomerRegisteredEvent) [in-process, no handler]
    DED->>DB: INSERT OutboxMessages (CustomerRegisteredNotification, JSON)
    UoW->>DB: SaveChangesAsync() — persists Customer + OutboxMessage atomically
    DB-->>UoW: ok

    Handler-->>Controller: CustomerDto {Id}
    Controller-->>Client: 201 Created {Id: guid}
```

---

## Workflow 2: Place Customer Order (Core Domain #1)

### Trigger
`POST /api/customers/{customerId}/orders` with JSON body `{ "products": [{id, quantity},...], "currency": "USD|EUR" }`.

### Entry Point
`CustomerOrdersController.AddCustomerOrder()` — `API/Orders/CustomerOrdersController.cs:65`

```csharp
public async Task<IActionResult> AddCustomerOrder([FromRoute] Guid customerId, [FromBody] CustomerOrderRequest request)
{
    await _mediator.Send(new PlaceCustomerOrderCommand(customerId, request.Products, request.Currency));
    return Created(string.Empty, null);
}
```

### Business Logic

**FluentValidation** (`PlaceCustomerOrderCommandValidator`):
- `CustomerId` must not be empty
- `Products` list must not be empty
- Each product validated by `ProductDtoValidator`
- `Currency` must be `"USD"` or `"EUR"`

**Handler** (`PlaceCustomerOrderCommandHandler.Handle()`):
1. Load `Customer` aggregate from `CustomerRepository.GetByIdAsync()` (EF Core with `IncludePaths` to load child `Order` and `OrderProduct` collections)
2. Fetch all product prices from DB via `ProductPriceProvider.GetAllProductPrices()` (Dapper, `orders.v_ProductPrices`)
3. Fetch FX conversion rates via `IForeignExchange.GetConversionRates()` (cache-aside, TTL midnight; underlying implementation is a hardcoded stub)
4. Call `Customer.PlaceOrder(orderProductsData, allProductPrices, currency, conversionRates)`:
   - `CheckRule(CustomerCannotOrderMoreThan2OrdersOnTheSameDayRule)` — max 2 orders per calendar day
   - `CheckRule(OrderMustHaveAtLeastOneProductRule)` — at least 1 product
   - `Order.CreateNew()` builds the `Order` entity and calculates `MoneyValue` using provided prices and FX rates
   - `CustomerRegisteredEvent` → `OrderPlacedEvent` added to domain events
5. **Return**: `orderId.Value` (`Guid`)

**During UoW commit** (`DomainEventsDispatcher.DispatchEventsAsync()`):
- In-process: `OrderPlacedEvent` → `OrderPlacedDomainEventHandler` creates a `Payment` entity (`PaymentRepository.AddAsync(new Payment(orderId))`)
- Outbox: `OrderPlacedNotification` serialised to `[app].[OutboxMessages]`
- Outbox: `PaymentCreatedNotification` serialised (because `Payment` constructor raises `PaymentCreatedEvent`)
- `SaveChangesAsync()` atomically commits: Customer (with new Order), new Payment, both OutboxMessages

### Data Access
| Operation | Class | SQL / EF |
|---|---|---|
| Load customer + orders | `CustomerRepository.GetByIdAsync()` | EF Core: `_context.Customers.IncludePaths(...).SingleAsync(x => x.Id == id)` |
| Load product prices | `ProductPriceProvider.GetAllProductPrices()` | `SELECT ProductId, Value, Currency FROM orders.v_ProductPrices` (Dapper) |
| Get FX rates | `ForeignExchange.GetConversionRates()` | `ICacheStore.Get()` → hardcoded stub if miss |
| Persist order | via `UnitOfWork` | EF Core `SaveChangesAsync()` — `Order` + `OrderProduct` rows as part of `Customer` aggregate |
| Persist payment | `OrderPlacedDomainEventHandler` → `PaymentRepository.AddAsync()` | EF Core tracked in same `SaveChangesAsync()` |
| Write Outbox rows | `DomainEventsDispatcher` | EF Core: `_ordersContext.OutboxMessages.Add(...)` |

### External Calls
`ForeignExchange.GetConversionRates()` is designed to call an external API but is currently a hardcoded stub.

### Response / Output
`201 Created` with empty body. The `orderId` is not included in the response body (returned from handler but discarded in controller).

### Key Files (in traversal order)
1. `API/Orders/CustomerOrdersController.cs`
2. `Application/Orders/PlaceCustomerOrder/PlaceCustomerOrderCommand.cs`
3. `Application/Orders/PlaceCustomerOrder/PlaceCustomerOrderCommandValidator.cs`
4. `Application/Orders/PlaceCustomerOrder/PlaceCustomerOrderCommandHandler.cs`
5. `Application/Orders/PlaceCustomerOrder/ProductPriceProvider.cs`
6. `Infrastructure/Domain/ForeignExchanges/ForeignExchange.cs`
7. `Domain/Customers/Customer.cs` — `PlaceOrder()` method
8. `Domain/Customers/Orders/Order.cs` — `CreateNew()` method
9. `Domain/Customers/Rules/CustomerCannotOrderMoreThan2OrdersOnTheSameDayRule.cs`
10. `Domain/Customers/Rules/OrderMustHaveAtLeastOneProductRule.cs`
11. `Application/Orders/PlaceCustomerOrder/OrderPlacedDomainEventHandler.cs`
12. `Infrastructure/Domain/UnitOfWork.cs`
13. `Infrastructure/Processing/DomainEventsDispatcher.cs`

### Error Paths
| Condition | Exception | HTTP Response |
|---|---|---|
| Invalid command (empty products / bad currency) | `InvalidCommandException` | 400 Bad Request |
| Customer has ≥2 orders today | `BusinessRuleValidationException` | 409 Conflict |
| Order has no products | `BusinessRuleValidationException` | 409 Conflict |
| Customer not found | `InvalidOperationException` (EF `SingleAsync`) | 500 Internal Server Error |
| Product prices not found / currency mismatch | Domain exception from `MoneyValue` rule | 409 Conflict |

### Diagram

![Place Order](images/place-order.png)

```mermaid
sequenceDiagram
    participant Client
    participant Controller as CustomerOrdersController
    participant Mediator as IMediator
    participant Validator as PlaceCustomerOrderCommandValidator
    participant Handler as PlaceCustomerOrderCommandHandler
    participant FX as ForeignExchange (IForeignExchange)
    participant Cache as MemoryCacheStore
    participant PProv as ProductPriceProvider
    participant Repo as CustomerRepository
    participant Customer as Customer (Aggregate)
    participant Order as Order (Entity)
    participant PayRepo as PaymentRepository
    participant UoW as UnitOfWork
    participant DED as DomainEventsDispatcher
    participant DB as SQL Server

    Client->>Controller: POST /api/customers/{customerId}/orders {products, currency}
    Controller->>Mediator: Send(PlaceCustomerOrderCommand)

    Mediator->>Validator: Validate(command)
    alt Validation fails (empty products, bad currency, empty customerId)
        Validator-->>Client: 400 Bad Request (InvalidCommandProblemDetails)
    end

    Mediator->>Handler: Handle(PlaceCustomerOrderCommand)

    Handler->>Repo: GetByIdAsync(CustomerId) — EF Core with IncludePaths(Orders, OrderProducts)
    DB-->>Handler: Customer with all Orders loaded

    Handler->>PProv: GetAllProductPrices(connection)
    PProv->>DB: SELECT from orders.v_ProductPrices
    DB-->>PProv: List<ProductPriceData>

    Handler->>FX: GetConversionRates()
    FX->>Cache: Get(ConversionRatesCacheKey)
    alt Cache miss
        Cache-->>FX: null
        FX->>FX: GetConversionRatesFromExternalApi() [hardcoded stub]
        FX->>Cache: Add(rates, key, midnight TTL)
    end
    FX-->>Handler: List<ConversionRate>

    Handler->>Customer: PlaceOrder(orderProductsData, allProductPrices, currency, conversionRates)

    Customer->>Customer: CheckRule(CustomerCannotOrderMoreThan2OrdersOnTheSameDayRule)
    alt Already 2 orders today
        Customer-->>Client: 409 Conflict (BusinessRuleValidationException)
    end

    Customer->>Customer: CheckRule(OrderMustHaveAtLeastOneProductRule)
    alt No products
        Customer-->>Client: 409 Conflict
    end

    Customer->>Order: Order.CreateNew(orderProductsData, prices, currency, rates)
    Order-->>Customer: new Order (with calculated MoneyValue)
    Customer->>Customer: AddDomainEvent(OrderPlacedEvent)
    Customer-->>Handler: OrderId

    Note over Handler,UoW: UnitOfWorkCommandHandlerWithResultDecorator wraps commit

    Handler->>UoW: CommitAsync() [via decorator]
    UoW->>DED: DispatchEventsAsync()

    DED->>Mediator: Publish(OrderPlacedEvent) [in-process]
    Mediator->>PayRepo: OrderPlacedDomainEventHandler → new Payment(orderId) → AddAsync
    DB-->>PayRepo: Payment tracked

    DED->>DB: INSERT OutboxMessages (OrderPlacedNotification, JSON)
    UoW->>DB: SaveChangesAsync() — Customer, Order, Payment, OutboxMessage atomic
    DB-->>UoW: ok

    Handler-->>Controller: orderId (Guid)
    Controller-->>Client: 201 Created
```

---

## Workflow 3: Change / Remove Order (Core Domain #2)

### Trigger
- **Change:** `PUT /api/customers/{customerId}/orders/{orderId}` with body `{ "products": [...], "currency": "..." }`
- **Remove:** `DELETE /api/customers/{customerId}/orders/{orderId}`

### Entry Points
- `CustomerOrdersController.ChangeCustomerOrder()` — `API/Orders/CustomerOrdersController.cs:83`
- `CustomerOrdersController.RemoveCustomerOrder()` — `API/Orders/CustomerOrdersController.cs:101`

### Business Logic — Change Order

**Handler:** `ChangeCustomerOrderCommandHandler.Handle()` (`Application/Orders/ChangeCustomerOrder/`)
1. Load `Customer` via `CustomerRepository.GetByIdAsync()` (includes all orders)
2. Fetch all product prices via `ProductPriceProvider.GetAllProductPrices()`
3. Fetch FX rates via `IForeignExchange.GetConversionRates()`
4. Call `Customer.ChangeOrder(orderId, allProductPrices, newOrderProducts, conversionRates, currency)`:
   - `CheckRule(OrderMustHaveAtLeastOneProductRule)` on the new product list
   - Find the child `Order` by `orderId`; call `Order.Change(prices, newProducts, rates, currency)`
   - Add `OrderChangedEvent` to domain events
5. UoW commit dispatches `OrderChangedEvent` in-process (no notification handler registered → no Outbox row written)

### Business Logic — Remove Order

**Handler:** `RemoveCustomerOrderCommandHandler.Handle()` (`Application/Orders/RemoveCustomerOrder/`)
1. Load `Customer` via `CustomerRepository.GetByIdAsync()`
2. Call `Customer.RemoveOrder(orderId)`:
   - Find child `Order`; call `Order.Remove()` which sets `_isRemoved = true`
   - Add `OrderRemovedEvent` to domain events
3. **Note:** `RemoveCustomerOrderCommandHandler` does not explicitly call `UoW.CommitAsync()` — this is handled by the `UnitOfWorkCommandHandlerDecorator` wrapping every void command handler
4. UoW commit dispatches `OrderRemovedEvent` in-process (no notification registered → no Outbox row)

### Data Access
| Operation | Handler | Access |
|---|---|---|
| Load customer | Both | EF Core `CustomerRepository.GetByIdAsync()` |
| Load product prices | ChangeOrder only | Dapper `ProductPriceProvider.GetAllProductPrices()` |
| FX rates | ChangeOrder only | `IForeignExchange.GetConversionRates()` (cached) |
| Persist changes | Both | EF Core `SaveChangesAsync()` via `UnitOfWork` |

### Response / Output
- Change: `200 OK` (empty body)
- Remove: `200 OK` (empty body; note `[ProducesResponseType(typeof(List<OrderDto>))]` annotation on delete action is incorrect — the handler returns `Unit` not a list)

### Key Files
**Change Order:**
1. `API/Orders/CustomerOrdersController.cs`
2. `Application/Orders/ChangeCustomerOrder/ChangeCustomerOrderCommand.cs`
3. `Application/Orders/ChangeCustomerOrder/ChangeCustomerOrderCommandHandler.cs`
4. `Domain/Customers/Customer.cs` — `ChangeOrder()` method
5. `Domain/Customers/Orders/Order.cs` — `Change()` method

**Remove Order:**
1. `API/Orders/CustomerOrdersController.cs`
2. `Application/Orders/RemoveCustomerOrder/RemoveCustomerOrderCommand.cs`
3. `Application/Orders/RemoveCustomerOrder/RemoveCustomerOrderCommandHandler.cs`
4. `Domain/Customers/Customer.cs` — `RemoveOrder()` method
5. `Domain/Customers/Orders/Order.cs` — `Remove()` method

### Error Paths
| Condition | Exception | HTTP Response |
|---|---|---|
| Change: no products in new list | `BusinessRuleValidationException` | 409 Conflict |
| Order not found in customer's list | `InvalidOperationException` (LINQ `Single`) | 500 Internal Server Error |
| Customer not found | `InvalidOperationException` (EF `SingleAsync`) | 500 Internal Server Error |

### Diagram

![Change/Remove Order](images/change-remove-order.png)

```mermaid
sequenceDiagram
    participant Client
    participant Controller as CustomerOrdersController
    participant Mediator as IMediator
    participant ChangeH as ChangeCustomerOrderCommandHandler
    participant RemoveH as RemoveCustomerOrderCommandHandler
    participant Repo as CustomerRepository
    participant Customer as Customer (Aggregate)
    participant FX as ForeignExchange
    participant PProv as ProductPriceProvider
    participant UoW as UnitOfWork
    participant DED as DomainEventsDispatcher
    participant DB as SQL Server

    alt Change Order (PUT)
        Client->>Controller: PUT /api/customers/{customerId}/orders/{orderId} {products, currency}
        Controller->>Mediator: Send(ChangeCustomerOrderCommand)
        Mediator->>ChangeH: Handle(ChangeCustomerOrderCommand)
        ChangeH->>Repo: GetByIdAsync(CustomerId)
        DB-->>ChangeH: Customer with Orders

        ChangeH->>PProv: GetAllProductPrices(connection)
        DB-->>ChangeH: List<ProductPriceData>

        ChangeH->>FX: GetConversionRates()
        FX-->>ChangeH: List<ConversionRate>

        ChangeH->>Customer: ChangeOrder(orderId, prices, newProducts, rates, currency)
        Customer->>Customer: CheckRule(OrderMustHaveAtLeastOneProductRule)
        alt No products
            Customer-->>Client: 409 Conflict
        end
        Customer->>Customer: order.Change(prices, newProducts, rates, currency)
        Customer->>Customer: AddDomainEvent(OrderChangedEvent)

        ChangeH->>UoW: CommitAsync()
        UoW->>DED: DispatchEventsAsync()
        DED->>Mediator: Publish(OrderChangedEvent) [no outbox notification registered]
        UoW->>DB: SaveChangesAsync()
        Controller-->>Client: 200 OK
    end

    alt Remove Order (DELETE)
        Client->>Controller: DELETE /api/customers/{customerId}/orders/{orderId}
        Controller->>Mediator: Send(RemoveCustomerOrderCommand)
        Mediator->>RemoveH: Handle(RemoveCustomerOrderCommand)
        RemoveH->>Repo: GetByIdAsync(CustomerId)
        DB-->>RemoveH: Customer with Orders

        RemoveH->>Customer: RemoveOrder(orderId)
        Customer->>Customer: order.Remove() — sets _isRemoved = true
        Customer->>Customer: AddDomainEvent(OrderRemovedEvent)

        Note over RemoveH,UoW: No explicit CommitAsync in RemoveCustomerOrderCommandHandler — UnitOfWorkDecorator handles it
        RemoveH->>UoW: CommitAsync() [via decorator]
        UoW->>DED: DispatchEventsAsync()
        DED->>Mediator: Publish(OrderRemovedEvent) [no outbox notification registered]
        UoW->>DB: SaveChangesAsync()
        Controller-->>Client: 200 OK
    end
```

---

## Workflow 4: Data Viewing & Query Workflows

### Trigger
- `GET /api/customers/{customerId}/orders` — list all orders for a customer
- `GET /api/customers/{customerId}/orders/{orderId}` — detailed order with products

### Entry Points
- `CustomerOrdersController.GetCustomerOrders()` — `CustomerOrdersController.cs:34`
- `CustomerOrdersController.GetCustomerOrderDetails()` — `CustomerOrdersController.cs:48`

### Business Logic
Query handlers have **no domain model involvement** — they bypass the `Customer` aggregate entirely and execute raw SQL via Dapper against database read views. No `UnitOfWork`, no `DomainEventsDispatcher`, no business rules.

### Data Access — Get Customer Orders
**Handler:** `GetCustomerOrdersQueryHandler` (`Application/Orders/GetCustomerOrders/`)
```sql
SELECT [Order].[Id], [Order].[IsRemoved], [Order].[Value], [Order].[Currency]
FROM orders.v_Orders AS [Order]
WHERE [Order].CustomerId = @CustomerId
```
Returns: `List<OrderDto>` (`{Id, IsRemoved, Value, Currency}`)

### Data Access — Get Order Details
**Handler:** `GetCustomerOrderDetailsQueryHandler` (`Application/Orders/GetCustomerOrderDetails/`)

Two queries executed sequentially on the same connection:
```sql
-- Query 1: order header
SELECT [Order].[Id], [Order].[IsRemoved], [Order].[Value], [Order].[Currency]
FROM orders.v_Orders AS [Order]
WHERE [Order].Id = @OrderId

-- Query 2: order line items
SELECT [Order].[ProductId] AS [Id], [Order].[Quantity], [Order].[Name], [Order].[Value], [Order].[Currency]
FROM orders.v_OrderProducts AS [Order]
WHERE [Order].OrderId = @OrderId
```
Returns: `OrderDetailsDto` with `Products: List<ProductDto>`

### Data Access — Get Customer Details (internal)
**Handler:** `GetCustomerDetailsQueryHandler` (`Application/Customers/GetCustomerDetails/`)
```sql
SELECT [Customer].[Id], [Customer].[Name], [Customer].[Email], [Customer].[WelcomeEmailWasSent]
FROM orders.v_Customers AS [Customer]
WHERE [Customer].[Id] = @CustomerId
```

### Response / Output
- `GET /orders` → `200 OK` with `[{id, isRemoved, value, currency}]`
- `GET /orders/{id}` → `200 OK` with `{id, isRemoved, value, currency, products: [{id, quantity, name, value, currency}]}`

### Key Files
1. `API/Orders/CustomerOrdersController.cs`
2. `Application/Orders/GetCustomerOrders/GetCustomerOrdersQuery.cs`
3. `Application/Orders/GetCustomerOrders/GetCustomerOrdersQueryHandler.cs`
4. `Application/Orders/GetCustomerOrderDetails/GetCustomerOrderDetailsQueryHandler.cs`
5. `Application/Orders/GetCustomerOrders/OrderDto.cs`
6. `Application/Orders/GetCustomerOrderDetails/OrderDetailsDto.cs`
7. `Infrastructure/Database/SqlConnectionFactory.cs`

### Error Paths
| Condition | Exception | HTTP Response |
|---|---|---|
| DB unavailable | `SqlException` | 500 Internal Server Error |
| `orderId` not found | `QuerySingleOrDefaultAsync` returns `null`; `order.Products = ...` throws `NullReferenceException` | 500 Internal Server Error |

### Diagram

![Query Orders](images/query-orders.png)

```mermaid
sequenceDiagram
    participant Client
    participant Controller as CustomerOrdersController
    participant Mediator as IMediator
    participant QH1 as GetCustomerOrdersQueryHandler
    participant QH2 as GetCustomerOrderDetailsQueryHandler
    participant QH3 as GetCustomerDetailsQueryHandler
    participant Dapper as Dapper (ISqlConnectionFactory)
    participant DB as SQL Server (views)

    alt GET Customer Orders
        Client->>Controller: GET /api/customers/{customerId}/orders
        Controller->>Mediator: Send(GetCustomerOrdersQuery)
        Mediator->>QH1: Handle(GetCustomerOrdersQuery)
        QH1->>Dapper: GetOpenConnection()
        QH1->>DB: SELECT Id, IsRemoved, Value, Currency FROM orders.v_Orders WHERE CustomerId=@CustomerId
        DB-->>QH1: List<OrderDto>
        QH1-->>Controller: List<OrderDto>
        Controller-->>Client: 200 OK [{id, isRemoved, value, currency}, ...]
    end

    alt GET Order Details
        Client->>Controller: GET /api/customers/{customerId}/orders/{orderId}
        Controller->>Mediator: Send(GetCustomerOrderDetailsQuery)
        Mediator->>QH2: Handle(GetCustomerOrderDetailsQuery)
        QH2->>DB: SELECT Id, IsRemoved, Value, Currency FROM orders.v_Orders WHERE Id=@OrderId
        DB-->>QH2: OrderDetailsDto (header)
        QH2->>DB: SELECT ProductId, Quantity, Name, Value, Currency FROM orders.v_OrderProducts WHERE OrderId=@OrderId
        DB-->>QH2: List<ProductDto>
        QH2->>QH2: order.Products = products.AsList()
        QH2-->>Controller: OrderDetailsDto
        Controller-->>Client: 200 OK {id, isRemoved, value, currency, products:[...]}
    end

    alt GET Customer Details (internal use)
        Client->>Mediator: Send(GetCustomerDetailsQuery)
        Mediator->>QH3: Handle(GetCustomerDetailsQuery)
        QH3->>DB: SELECT Id, Name, Email, WelcomeEmailWasSent FROM orders.v_Customers WHERE Id=@CustomerId
        DB-->>QH3: CustomerDetailsDto
        QH3-->>Client: CustomerDetailsDto
    end

    Note over QH1,DB: All query handlers bypass domain model entirely — pure Dapper read from SQL views
```

---

## Workflow 5: Outbox Background Processor

### Trigger
Quartz.NET cron `0/15 * * ? * *` — fires every 15 seconds. Triggered automatically when `ApplicationStartup.StartQuartz()` is called during application startup.

### Entry Point
`ProcessOutboxJob.Execute()` — `Infrastructure/Processing/Outbox/ProcessOutboxJob.cs`

```csharp
[DisallowConcurrentExecution]
public class ProcessOutboxJob : IJob {
    public async Task Execute(IJobExecutionContext context) {
        await CommandsExecutor.Execute(new ProcessOutboxCommand());
    }
}
```

### Business Logic
`ProcessOutboxCommandHandler.Handle()` (`Infrastructure/Processing/Outbox/ProcessOutboxCommandHandler.cs`):
1. Open SQL connection via `ISqlConnectionFactory`
2. `SELECT Id, Type, Data FROM [app].[OutboxMessages] WHERE ProcessedDate IS NULL` (Dapper)
3. For each message:
   - Resolve CLR type: `Assemblies.Application.GetType(message.Type)` (assembly-qualified type name stored in `Type` column)
   - Deserialise: `JsonConvert.DeserializeObject(message.Data, type)` → `IDomainEventNotification`
   - Push `OutboxMessageContextEnricher` to Serilog `LogContext`
   - `await _mediator.Publish(request)` — dispatches to registered `INotificationHandler<>` implementations
   - `UPDATE [app].[OutboxMessages] SET ProcessedDate=@Date WHERE Id=@Id`

**Notification handlers invoked from Outbox:**

| Notification | Handler | Action |
|---|---|---|
| `CustomerRegisteredNotification` | `CustomerRegisteredNotificationHandler` | `ICommandsScheduler.EnqueueAsync(MarkCustomerAsWelcomedCommand)` |
| `OrderPlacedNotification` | `OrderPlacedNotificationHandler` | (implementation details not shown; no-op or logging) |
| `PaymentCreatedNotification` | `PaymentCreatedNotificationHandler` | `ICommandsScheduler.EnqueueAsync(SendEmailAfterPaymentCommand)` |

`ICommandsScheduler.EnqueueAsync()` (`CommandsScheduler`) writes to `[app].[InternalCommands]` via Dapper INSERT.

### Data Access
| Operation | SQL |
|---|---|
| Read pending messages | `SELECT Id, Type, Data FROM [app].[OutboxMessages] WHERE ProcessedDate IS NULL` |
| Mark as processed | `UPDATE [app].[OutboxMessages] SET ProcessedDate=@Date WHERE Id=@Id` |
| Enqueue internal command | `INSERT INTO [app].[InternalCommands] ([Id], [EnqueueDate], [Type], [Data]) VALUES (...)` |

### Key Files
1. `Infrastructure/Processing/Outbox/ProcessOutboxJob.cs`
2. `Infrastructure/Processing/CommandsExecutor.cs`
3. `Infrastructure/Processing/Outbox/ProcessOutboxCommandHandler.cs`
4. `Application/Customers/IntegrationHandlers/CustomerRegisteredNotificationHandler.cs`
5. `Application/Payments/PaymentCreatedNotificationHandler.cs`
6. `Infrastructure/Processing/CommandsScheduler.cs`
7. `Infrastructure/ApplicationStartup.cs` — `StartQuartz()` method

### Error Paths
| Condition | Behaviour |
|---|---|
| Type deserialization fails (renamed class) | `Exception` propagates to Quartz; job retried on next trigger; message retried indefinitely |
| `IMediator.Publish()` throws | Same — `ProcessedDate` not set; message retried |
| DB unavailable | `SqlException` → Quartz logs error; retried on next trigger |

### Diagram

![Outbox Processing](images/outbox-processing.png)

```mermaid
sequenceDiagram
    participant Quartz as Quartz Scheduler
    participant Job as ProcessOutboxJob
    participant Executor as CommandsExecutor (static)
    participant Handler as ProcessOutboxCommandHandler
    participant Dapper as Dapper (ISqlConnectionFactory)
    participant DB as SQL Server ([app].[OutboxMessages])
    participant Mediator as IMediator
    participant NotifH as Notification Handlers

    loop Every 15 seconds (cron 0/15 * * ? * *)
        Quartz->>Job: Execute(IJobExecutionContext)
        Job->>Executor: CommandsExecutor.Execute(new ProcessOutboxCommand())
        Executor->>Executor: CompositionRoot.BeginLifetimeScope()
        Executor->>Mediator: mediator.Send(ProcessOutboxCommand)
        Mediator->>Handler: Handle(ProcessOutboxCommand)

        Handler->>Dapper: GetOpenConnection()
        Handler->>DB: SELECT Id, Type, Data FROM [app].[OutboxMessages] WHERE ProcessedDate IS NULL
        DB-->>Handler: List<OutboxMessageDto>

        loop For each unprocessed message
            Handler->>Handler: Assemblies.Application.GetType(message.Type)
            Handler->>Handler: JsonConvert.DeserializeObject(message.Data, type)
            Note over Handler: Deserialize to IDomainEventNotification

            Handler->>Mediator: Publish(IDomainEventNotification)

            alt CustomerRegisteredNotification
                Mediator->>NotifH: CustomerRegisteredNotificationHandler.Handle()
                NotifH->>DB: INSERT [app].[InternalCommands] (MarkCustomerAsWelcomedCommand)
            end
            alt OrderPlacedNotification
                Mediator->>NotifH: OrderPlacedNotificationHandler.Handle()
            end
            alt PaymentCreatedNotification
                Mediator->>NotifH: PaymentCreatedNotificationHandler.Handle()
                NotifH->>DB: INSERT [app].[InternalCommands] (SendEmailAfterPaymentCommand)
            end

            Handler->>DB: UPDATE [app].[OutboxMessages] SET ProcessedDate=@Date WHERE Id=@Id
        end

        Handler-->>Mediator: Unit.Value
    end

    Note over Job,DB: [DisallowConcurrentExecution] prevents overlapping runs
```

---

## Workflow 6: Internal Commands Background Processor

### Trigger
Quartz.NET cron `0/15 * * ? * *` — fires every 15 seconds, same schedule as the Outbox processor but a separate `IJob` instance.

### Entry Point
`ProcessInternalCommandsJob.Execute()` — `Infrastructure/Processing/InternalCommands/ProcessInternalCommandsJob.cs`

```csharp
[DisallowConcurrentExecution]
public class ProcessInternalCommandsJob : IJob {
    public async Task Execute(IJobExecutionContext context) {
        await CommandsExecutor.Execute(new ProcessInternalCommandsCommand());
    }
}
```

### Business Logic
`ProcessInternalCommandsCommandHandler.Handle()`:
1. `SELECT Type, Data FROM [app].[InternalCommands] WHERE ProcessedDate IS NULL` (Dapper)
2. For each row:
   - `Assemblies.Application.GetType(cmd.Type)` → resolve CLR type
   - `JsonConvert.DeserializeObject(cmd.Data, type)` → reconstitute command object
   - `CommandsExecutor.Execute(commandToProcess)` — resolves a new Autofac lifetime scope, calls `IMediator.Send()`

**When the command dispatches through `UnitOfWorkCommandHandlerDecorator`:**
- After handler execution, the decorator checks `if (command is InternalCommandBase)`
- If true: `UPDATE [app].[InternalCommands] SET ProcessedDate=UtcNow WHERE Id=cmd.Id`
- Then `UnitOfWork.CommitAsync()` → `SaveChangesAsync()`

**Commands currently processed:**

| Command | Handler | Domain Action |
|---|---|---|
| `MarkCustomerAsWelcomedCommand` | `MarkCustomerAsWelcomedCommandHandler` | `Customer.MarkAsWelcomedByEmail()` → sets `_welcomeEmailWasSent = true` |
| `SendEmailAfterPaymentCommand` | `SendEmailAfterPaymentCommandHandler` | `EmailSender.SendEmailAsync()` (stub) + `Payment.MarkEmailNotificationIsSent()` |

### Data Access
| Operation | SQL |
|---|---|
| Read pending commands | `SELECT Type, Data FROM [app].[InternalCommands] WHERE ProcessedDate IS NULL` |
| Mark as processed (in `UoWDecorator`) | `UPDATE [app].[InternalCommands] SET ProcessedDate=@Date WHERE Id=@Id` |
| Load Customer (MarkWelcome) | EF Core `CustomerRepository.GetByIdAsync()` |
| Load Payment (SendEmail) | EF Core `PaymentRepository.GetByIdAsync()` |
| Persist changes | `UnitOfWork.CommitAsync()` → `SaveChangesAsync()` |

### Key Files
1. `Infrastructure/Processing/InternalCommands/ProcessInternalCommandsJob.cs`
2. `Infrastructure/Processing/InternalCommands/ProcessInternalCommandsCommandHandler.cs`
3. `Infrastructure/Processing/UnitOfWorkCommandHandlerDecorator.cs` — sets `ProcessedDate`
4. `Application/Customers/IntegrationHandlers/MarkCustomerAsWelcomedCommandHandler.cs`
5. `Application/Payments/SendEmailAfterPayment/SendEmailAfterPaymentCommandHandler.cs`
6. `Infrastructure/Processing/CommandsExecutor.cs`
7. `Infrastructure/CompositionRoot.cs`

### Error Paths
| Condition | Behaviour |
|---|---|
| Handler throws exception | `ProcessedDate` not set (UoWDecorator rolls back); command retried on next tick |
| Type name not resolvable | `NullReferenceException` on `GetType()` result; retried indefinitely |
| `EmailSender.SendEmailAsync()` is a no-op | Silent — no exception, payment marked as notified even though no email was sent |

### Diagram

![Internal Commands](images/internal-commands.png)

```mermaid
sequenceDiagram
    participant Quartz as Quartz Scheduler
    participant Job as ProcessInternalCommandsJob
    participant Executor as CommandsExecutor (static)
    participant Handler as ProcessInternalCommandsCommandHandler
    participant Dapper as Dapper (ISqlConnectionFactory)
    participant DB as SQL Server ([app].[InternalCommands])
    participant Mediator as IMediator
    participant WelcomeH as MarkCustomerAsWelcomedCommandHandler
    participant EmailH as SendEmailAfterPaymentCommandHandler
    participant CustomerRepo as CustomerRepository
    participant EmailSvc as EmailSender (stub)
    participant UoWDec as UnitOfWorkDecorator

    loop Every 15 seconds (cron 0/15 * * ? * *)
        Quartz->>Job: Execute(IJobExecutionContext)
        Job->>Executor: CommandsExecutor.Execute(new ProcessInternalCommandsCommand())
        Executor->>Mediator: mediator.Send(ProcessInternalCommandsCommand)
        Mediator->>Handler: Handle(ProcessInternalCommandsCommand)

        Handler->>Dapper: GetOpenConnection()
        Handler->>DB: SELECT Type, Data FROM [app].[InternalCommands] WHERE ProcessedDate IS NULL
        DB-->>Handler: List<InternalCommandDto>

        loop For each pending command
            Handler->>Handler: Assemblies.Application.GetType(cmd.Type)
            Handler->>Handler: JsonConvert.DeserializeObject(cmd.Data, type)
            Handler->>Executor: CommandsExecutor.Execute(commandToProcess)

            alt MarkCustomerAsWelcomedCommand
                Executor->>Mediator: mediator.Send(MarkCustomerAsWelcomedCommand)
                Mediator->>UoWDec: UnitOfWorkCommandHandlerDecorator.Handle()
                UoWDec->>WelcomeH: Handle(MarkCustomerAsWelcomedCommand)
                WelcomeH->>CustomerRepo: GetByIdAsync(customerId)
                DB-->>WelcomeH: Customer
                WelcomeH->>WelcomeH: customer.MarkAsWelcomedByEmail()
                WelcomeH-->>UoWDec: Unit.Value
                UoWDec->>DB: UPDATE InternalCommands SET ProcessedDate=now WHERE Id=cmd.Id
                UoWDec->>DB: SaveChangesAsync()
            end

            alt SendEmailAfterPaymentCommand
                Executor->>Mediator: mediator.Send(SendEmailAfterPaymentCommand)
                Mediator->>UoWDec: UnitOfWorkCommandHandlerDecorator.Handle()
                UoWDec->>EmailH: Handle(SendEmailAfterPaymentCommand)
                EmailH->>EmailSvc: SendEmailAsync(EmailMessage) [STUB — no-op]
                EmailH->>DB: PaymentRepository.GetByIdAsync(paymentId)
                EmailH->>EmailH: payment.MarkEmailNotificationIsSent()
                EmailH-->>UoWDec: Unit.Value
                UoWDec->>DB: UPDATE InternalCommands SET ProcessedDate=now WHERE Id=cmd.Id
                UoWDec->>DB: SaveChangesAsync()
            end
        end
    end

    Note over Handler,DB: ProcessedDate set by UnitOfWorkDecorator (InternalCommandBase check), not by ProcessInternalCommandsCommandHandler itself
```

---

## Workflow 7: Payment Creation & Email Notification

This workflow spans three asynchronous phases across up to 30 seconds total latency after an order is placed.

### Trigger
Originates from `Customer.PlaceOrder()` raising `OrderPlacedEvent` (within the Place Order HTTP request).

### Phase 1 — Synchronous (within HTTP request)

During `DomainEventsDispatcher.DispatchEventsAsync()`:

1. `OrderPlacedEvent` is published in-process via `IMediator.Publish()`
2. `OrderPlacedDomainEventHandler.Handle()` fires:
   ```csharp
   var newPayment = new Payment(notification.OrderId);
   await _paymentRepository.AddAsync(newPayment);
   ```
3. `Payment` constructor raises `PaymentCreatedEvent`
4. `DomainEventsDispatcher` resolves `PaymentCreatedNotification` and writes it to `[app].[OutboxMessages]`
5. `UnitOfWork.SaveChangesAsync()` commits: Order, Payment, OutboxMessage (all atomic)

### Phase 2 — Async via Outbox (up to 15 seconds later)

`ProcessOutboxJob` fires:
1. `PaymentCreatedNotification` row is read from Outbox
2. `PaymentCreatedNotificationHandler.Handle()` executes:
   ```csharp
   await _commandsScheduler.EnqueueAsync(new SendEmailAfterPaymentCommand(Guid.NewGuid(), request.PaymentId));
   ```
3. `CommandsScheduler.EnqueueAsync()` writes `SendEmailAfterPaymentCommand` to `[app].[InternalCommands]`
4. Outbox row is marked `ProcessedDate = UtcNow`

### Phase 3 — Async via Internal Commands (up to 15 seconds after Phase 2)

`ProcessInternalCommandsJob` fires:
1. `SendEmailAfterPaymentCommand` is read from `[app].[InternalCommands]`
2. `SendEmailAfterPaymentCommandHandler.Handle()` executes:
   ```csharp
   var emailMessage = new EmailMessage("from@email.com", "to@email.com", "content"); // hardcoded!
   await _emailSender.SendEmailAsync(emailMessage); // STUB — no-op
   var payment = await _paymentRepository.GetByIdAsync(request.PaymentId);
   payment.MarkEmailNotificationIsSent();
   ```
3. `UnitOfWorkDecorator` marks InternalCommand as processed and commits `SaveChangesAsync()`

### Total Latency
- Phase 1: Synchronous, within HTTP request (~milliseconds)
- Phase 2: Up to 15 seconds after Phase 1
- Phase 3: Up to 15 seconds after Phase 2
- **Total: up to ~30 seconds** from order placement to "email sent" (though email is a stub)

### Key Files
1. `Domain/Customers/Orders/Events/OrderPlacedEvent.cs`
2. `Application/Orders/PlaceCustomerOrder/OrderPlacedDomainEventHandler.cs`
3. `Domain/Payments/Payment.cs`
4. `Infrastructure/Processing/DomainEventsDispatcher.cs`
5. `Application/Payments/PaymentCreatedNotification.cs`
6. `Application/Payments/PaymentCreatedNotificationHandler.cs`
7. `Infrastructure/Processing/CommandsScheduler.cs`
8. `Application/Payments/SendEmailAfterPayment/SendEmailAfterPaymentCommandHandler.cs`
9. `Infrastructure/Emails/EmailSender.cs`

### Error Paths
| Phase | Condition | Behaviour |
|---|---|---|
| 1 | `PaymentRepository.AddAsync` fails | Exception → `SaveChangesAsync()` rolls back everything; no Outbox written |
| 2 | Outbox notification fails | Retried on next Quartz tick indefinitely |
| 3 | `EmailSender.SendEmailAsync()` (stub) throws | Exception → `ProcessedDate` not set; command retried next tick |
| 3 | Payment already marked as notified | `payment.MarkEmailNotificationIsSent()` called again (idempotency depends on domain method implementation) |

### Diagram

![Payment Notification](images/payment-notification.png)

```mermaid
sequenceDiagram
    participant OrderH as PlaceCustomerOrderCommandHandler
    participant UoW as UnitOfWork
    participant DED as DomainEventsDispatcher
    participant Mediator as IMediator
    participant PayHandler as OrderPlacedDomainEventHandler
    participant PayRepo as PaymentRepository
    participant DB as SQL Server
    participant Outbox as [app].[OutboxMessages]
    participant OutboxJob as ProcessOutboxJob (Quartz)
    participant PNotifH as PaymentCreatedNotificationHandler
    participant Scheduler as CommandsScheduler
    participant IntCmd as [app].[InternalCommands]
    participant ICJob as ProcessInternalCommandsJob (Quartz)
    participant EmailH as SendEmailAfterPaymentCommandHandler
    participant EmailSvc as EmailSender (stub)

    Note over OrderH,DB: Phase 1 — Order Placement (synchronous, within HTTP request)
    OrderH->>UoW: CommitAsync()
    UoW->>DED: DispatchEventsAsync()
    DED->>Mediator: Publish(OrderPlacedEvent) [in-process]
    Mediator->>PayHandler: Handle(OrderPlacedEvent)
    PayHandler->>PayRepo: AddAsync(new Payment(orderId))
    PayRepo->>DB: EF Core track new Payment entity

    DED->>DB: INSERT Outbox (OrderPlacedNotification)
    DED->>DB: INSERT Outbox (PaymentCreatedNotification) [Payment raises PaymentCreatedEvent]
    UoW->>DB: SaveChangesAsync() — Order + Payment + OutboxMessages atomic
    DB-->>UoW: ok

    Note over OutboxJob,EmailSvc: Phase 2 — Outbox Processing (async, up to 15s later)
    OutboxJob->>Mediator: Publish(PaymentCreatedNotification)
    Mediator->>PNotifH: Handle(PaymentCreatedNotification)
    PNotifH->>Scheduler: EnqueueAsync(SendEmailAfterPaymentCommand)
    Scheduler->>IntCmd: INSERT [app].[InternalCommands] (SendEmailAfterPaymentCommand, JSON)
    DB-->>PNotifH: ok

    Note over ICJob,EmailSvc: Phase 3 — Internal Command Execution (async, up to 15s later)
    ICJob->>Mediator: Send(SendEmailAfterPaymentCommand)
    Mediator->>EmailH: Handle(SendEmailAfterPaymentCommand)
    EmailH->>EmailSvc: SendEmailAsync(from@email.com, to@email.com, content) [STUB]
    EmailH->>PayRepo: GetByIdAsync(paymentId)
    EmailH->>EmailH: payment.MarkEmailNotificationIsSent()
    EmailH->>DB: SaveChangesAsync()
```

---

## Workflow 8: Welcome Email Flow (Post-Registration Notification)

This is the second notification workflow, triggered by customer registration and closely mirroring the payment notification pattern.

### Trigger
`CustomerRegisteredEvent` raised during `Customer.CreateRegistered()` (within the Register Customer HTTP request).

### Flow Summary

| Phase | Trigger | Handler | Action |
|---|---|---|---|
| 1 (sync) | `CustomerRegisteredEvent` in UoW | `DomainEventsDispatcher` | Write `CustomerRegisteredNotification` to `[app].[OutboxMessages]` |
| 2 (async, ≤15s) | Outbox job | `CustomerRegisteredNotificationHandler` | `CommandsScheduler.EnqueueAsync(MarkCustomerAsWelcomedCommand)` |
| 3 (async, ≤15s) | InternalCommands job | `MarkCustomerAsWelcomedCommandHandler` | `customer.MarkAsWelcomedByEmail()` → sets `_welcomeEmailWasSent = true` |

**Note:** No actual email is sent during this flow. The `CustomerRegisteredNotificationHandler` has a comment `// Send welcome e-mail message...` but only schedules `MarkCustomerAsWelcomedCommand`. The stub `EmailSender` is not called at all in this path — only the welcome flag is updated on the `Customer` entity.

### Key Files
1. `Domain/Customers/CustomerRegisteredEvent.cs`
2. `Application/Customers/IntegrationHandlers/CustomerRegisteredNotification.cs`
3. `Application/Customers/IntegrationHandlers/CustomerRegisteredNotificationHandler.cs`
4. `Application/Customers/MarkCustomerAsWelcomedCommand.cs`
5. `Application/Customers/IntegrationHandlers/MarkCustomerAsWelcomedCommandHandler.cs`
6. `Domain/Customers/Customer.cs` — `MarkAsWelcomedByEmail()` method

---

## Workflows Not Present

| Category | Status |
|---|---|
| Authentication & Session | **Not implemented.** No login, logout, JWT, OAuth, or session management. API is fully open. |
| Admin / Management Flows | **Not present.** No admin controllers, no role model. |
| User-facing notifications (SMS, push) | **Not present.** Only email (stubbed) is modelled. |
| Reporting / Export | **Not present.** No report generation, no CSV/PDF export. |
| Pagination / Filtering | **Not present.** Query handlers return all matching rows without pagination. |
