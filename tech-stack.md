[← Back to README](README.md)

---

# Tech Stack — sample-dotnet-core-cqrs-api

> Generated: 2026-02-26
> Sources: all six `.csproj` files, `appsettings*.json`, `hosting*.json`, `launchSettings.json`, `.github/workflows/buildPipeline.yml`, `SampleProject.API.sln`

---

## 1. Language & Runtime

| Property | Value |
|---|---|
| **Language** | C# |
| **C# Language Version** | 7.2 (pinned in `SampleProject.API`, `SampleProject.Infrastructure`, `SampleProject.Domain` via `<LangVersion>7.2</LangVersion>`; not pinned in `SampleProject.Application`, defaulting to the SDK default) |
| **Target Framework** | `netcoreapp3.1` — all six projects |
| **SDK Version** | `3.1.301` (pinned in `.github/workflows/buildPipeline.yml` via `dotnet-version: 3.1.301`) |
| **Platform** | Cross-platform (CI runs on `ubuntu-latest`; dev profiles target `http://localhost:5001`) |

No `global.json` is present, so the SDK version is only enforced in CI. Local development uses whatever `dotnet` SDK is installed.

---

## 2. Frameworks

| Framework | Version | Project(s) | Notes |
|---|---|---|---|
| **ASP.NET Core** | 3.1 (via `Microsoft.NET.Sdk.Web`) | `SampleProject.API` | Web host, MVC controllers, middleware pipeline |
| **MediatR** | 8.0.0 | `SampleProject.Domain`, `SampleProject.API` (transitive) | CQRS mediator; `IRequest`, `IRequestHandler`, `INotificationHandler` |
| **Autofac** | 4.9.4 | `SampleProject.Infrastructure` | IoC container core |
| **Autofac.Extensions.DependencyInjection** | 5.0.1 | `SampleProject.API`, `SampleProject.Infrastructure` | Replaces the built-in ASP.NET Core container via `AutofacServiceProviderFactory` |
| **Autofac.Extras.CommonServiceLocator** | 5.0.0 | `SampleProject.API`, `SampleProject.Infrastructure` | Used by static `CompositionRoot` / `CommandsExecutor` / `QueriesExecutor` |
| **FluentValidation** | 8.6.1 | `SampleProject.API` (transitive), `SampleProject.Application` | Command validation via `CommandValidationBehavior` pipeline behaviour |
| **Quartz.NET** | 3.0.7 | `SampleProject.API` (transitive), `SampleProject.Infrastructure` | Background job scheduling for Outbox processor and InternalCommands processor (every 15 s) |
| **Hellang.Middleware.ProblemDetails** | 3.1.0 | `SampleProject.API` | Converts exceptions to RFC 7807 JSON error responses |
| **Swashbuckle.AspNetCore** | 5.0.0-rc4 | `SampleProject.API` | OpenAPI/Swagger document generation and UI |

---

## 3. Data Access

### Write Model — Entity Framework Core

| Package | Version | Project |
|---|---|---|
| `Microsoft.EntityFrameworkCore` | 3.1.0 | `SampleProject.Infrastructure` |
| `Microsoft.EntityFrameworkCore.SqlServer` | 3.1.0 | `SampleProject.Infrastructure` |

- Single `DbContext`: `OrdersContext` (`Infrastructure/Database/OrdersContext.cs`)
- `DbSet<Customer>`, `DbSet<Product>`, `DbSet<Payment>`, `DbSet<OutboxMessage>`, `DbSet<InternalCommand>`
- Fluent API entity configurations via `IEntityTypeConfiguration<T>` (one class per aggregate in `Infrastructure/Domain/*/`)
- Custom `StronglyTypedIdValueConverterSelector` + `TypedIdValueConverter<T>` (`Infrastructure/SeedWork/`) auto-map all `TypedIdValueBase` subclasses to `Guid` DB columns
- **No EF Core Migrations** — schema is initialised via raw SQL (`InitializeDatabase.sql`); `ClearData.sql` provided for test teardown

### Read Model — Dapper

| Package | Version | Project(s) |
|---|---|---|
| `Dapper` | 2.0.30 | `SampleProject.API`, `SampleProject.Application`, `SampleProject.Infrastructure`, `SampleProject.IntegrationTests` |

- Query handlers (`GetCustomerDetailsQueryHandler`, `GetCustomerOrdersQueryHandler`, `GetCustomerOrderDetailsQueryHandler`) use `ISqlConnectionFactory.GetOpenConnection()` to obtain a raw `SqlConnection`
- Raw SQL targets database views (e.g., `orders.v_Customers`) rather than base tables
- Results mapped directly into DTO types; no ORM materialisation overhead

### Database Engine

**Microsoft SQL Server** — inferred from `Microsoft.EntityFrameworkCore.SqlServer` and T-SQL syntax in `InitializeDatabase.sql`. Connection string key: `OrdersConnectionString` (placeholder value `"ConnectionStringToChange"` in `appsettings.json`).

### Migrations

None. Schema management is entirely via the hand-authored `InitializeDatabase.sql` script included in the solution items.

---

## 4. Dependency Injection / IoC

**Container:** Autofac 4.9.4, bridged to ASP.NET Core via `Autofac.Extensions.DependencyInjection` 5.0.1.

**Registration entry point:** `Startup.ConfigureContainer(ContainerBuilder)` → `ApplicationStartup.Initialize(...)` (`Infrastructure/ApplicationStartup.cs`).

**Module structure** — each Autofac `Module` encapsulates a cohesive slice:

| Module | File | Lifecycle of key registrations |
|---|---|---|
| `DataAccessModule` | `Infrastructure/Database/DataAccessModule.cs` | `OrdersContext` per-lifetime-scope; `SqlConnectionFactory` singleton |
| `MediatorModule` | `Infrastructure/Processing/MediatorModule.cs` | All `IRequestHandler<>` implementations; contravariant registration via `RegisterAssemblyTypes` |
| `DomainModule` | `Infrastructure/Domain/DomainModule.cs` | `ICustomerUniquenessChecker`, `IForeignExchange` |
| `ProcessingModule` | `Infrastructure/Processing/ProcessingModule.cs` | `DomainEventsDispatcher`, `CommandsScheduler`, `CommandsExecutor`, `QueriesExecutor` |
| `LoggingModule` | `Infrastructure/Logging/LoggingModule.cs` | `ICommandHandler` decorator chain (logging → unit-of-work → handler) |
| `EmailModule` | `Infrastructure/Emails/EmailModule.cs` | `IEmailSender` → `EmailSender` |
| `CachingModule` | `Infrastructure/Caching/CachingModule.cs` | `ICacheStore` → `MemoryCacheStore` singleton |
| `QuartzModule` | `Infrastructure/Quartz/QuartzModule.cs` | `IScheduler` singleton; custom `JobFactory` for DI-aware job creation |

**Static service locator:** `CompositionRoot` (static class in `Infrastructure/`) holds the built `IContainer`; used by the static `CommandsExecutor.Execute()` and `QueriesExecutor.Execute()` for Quartz job execution outside the request lifetime scope.

---

## 5. Authentication & Security Libraries

**None.** The repository has no authentication or authorisation libraries. The API is fully open — no `[Authorize]` attributes, no JWT middleware, no OAuth, no session management.

The only request-identity mechanism is the `CorrelationMiddleware` (`API/Configuration/CorrelationMiddleware.cs`), which generates a `Guid` correlation ID per request and injects it as the `CorrelationId` HTTP header. This is a tracing concern, not a security one.

`Microsoft.Extensions.Configuration.UserSecrets` 3.1.0 is referenced (in `SampleProject.API.csproj`, `<UserSecretsId>54e8eb06-aaa1-4fff-9f05-3ced1cb623c2</UserSecretsId>`), but only for local developer secrets (e.g., the SQL connection string) — not for production secrets management.

---

## 6. Frontend Stack

**None.** This repository is a pure REST API backend. No JavaScript, TypeScript, CSS, or frontend build tooling is present. The only browser interface is the Swagger UI served by Swashbuckle at `/swagger`.

---

## 7. Testing Frameworks

| Package | Version | Project | Role |
|---|---|---|---|
| `nunit` | 3.12.0 | Both test projects | Test framework |
| `NUnit3TestAdapter` | 3.15.1 | Both test projects | Enables `dotnet test` to discover NUnit tests |
| `Microsoft.NET.Test.Sdk` | 16.2.0 | Both test projects | Required MSBuild glue for `dotnet test` |
| `NSubstitute` | 4.2.1 | Both test projects | Mocking / substitution |
| `Dapper` | 2.0.30 | `SampleProject.IntegrationTests` | Direct DB queries in test helpers |
| `System.Data.SqlClient` | 4.5.1 | `SampleProject.IntegrationTests` | SQL connection for integration test setup/teardown |

**Test organisation:**

- **Unit tests** (`SampleProject.UnitTests`) — test the Domain layer in isolation; reference only `SampleProject.Domain`. Cover `Customer` aggregate methods, order placement rules, and `MoneyValue` value object.
- **Integration tests** (`SampleProject.IntegrationTests`) — exercise the full stack against a real SQL Server database; reference `SampleProject.Application` and `SampleProject.Infrastructure`. Use `ApplicationStartup` to bootstrap a real Autofac container with a test DB.

**CI test execution:** only unit tests run in the GitHub Actions pipeline (`--filter UnitTests`). Integration tests are not run in CI (require a live SQL Server).

**Coverage tooling:** none configured.

---

## 8. Logging & Observability

| Package | Version | Project | Role |
|---|---|---|---|
| `Serilog` | 2.9.0 | `SampleProject.Infrastructure` | Core logging library |
| `Serilog.Formatting.Compact` | 1.1.0 | `SampleProject.API` | CLEF (Compact Log Event Format) JSON formatter |
| `Serilog.Sinks.Console` | 3.1.1 | `SampleProject.API` | Console log output |
| `Serilog.Sinks.RollingFile` | 3.3.0 | `SampleProject.API` | File log output with daily rolling |

**Configuration:** Serilog is configured programmatically in `Startup.cs`. Log levels from `appsettings.json`:

| Logger | Development / Default | Production |
|---|---|---|
| Default | `Trace` | `Debug` |
| System | `Information` | `Information` |
| Microsoft | `None` | `Information` |

**Correlation ID tracing:** `LoggingCommandHandlerDecorator` and `LoggingCommandHandlerWithResultDecorator` (`Infrastructure/Logging/`) wrap every command handler execution and include the correlation ID from `IExecutionContextAccessor` in every log entry.

**No APM or distributed tracing** (no OpenTelemetry, Application Insights, Datadog, etc.).

---

## 9. Build & Task Tooling

**Build system:** MSBuild via `dotnet CLI` — no Makefile, Grunt, Gulp, or other task runner.

**Solution file:** `src/SampleProject.API.sln` (Visual Studio 2019 format, `VisualStudioVersion = 16.0.29613.14`).

**CI pipeline:** GitHub Actions (`.github/workflows/buildPipeline.yml`)

```yaml
on:
  push:    { branches: [master] }
  pull_request: { branches: [master] }

runs-on: ubuntu-latest
dotnet-version: 3.1.301

steps:
  - actions/checkout@v2
  - actions/setup-dotnet@v1
  - dotnet restore   (working-directory: ./src)
  - dotnet build --configuration Release --no-restore
  - dotnet test  --configuration Release --no-restore --filter UnitTests
```

Pipeline triggers on push/PR to `master`. No deployment step, no container build, no artifact publishing.

---

## 10. Package Management

**Package manager:** NuGet (standard `<PackageReference>` in SDK-style `.csproj`; no `packages.config`).

**No `Directory.Build.props`, `Directory.Packages.props`, or central package versioning** — versions are pinned individually per project.

**Total direct NuGet references by project:**

| Project | Direct packages |
|---|---|
| `SampleProject.API` | 12 |
| `SampleProject.Application` | 3 |
| `SampleProject.Domain` | 1 |
| `SampleProject.Infrastructure` | 9 |
| `SampleProject.IntegrationTests` | 6 |
| `SampleProject.UnitTests` | 4 |
| **Total direct (deduplicated)** | **~20 unique packages** |

All versions are hard-pinned (no floating version specifiers like `*` or `[3.0,)`). No `NuGet.Config` custom feed configuration; packages resolved from `nuget.org`.

---

## 11. Containerization & Infrastructure

**No Docker.** No `Dockerfile`, `docker-compose.yml`, `.dockerignore`, or container registry configuration exists in the repository.

**No IaC.** No Terraform, Pulumi, AWS CDK, Bicep, or Kubernetes manifests.

**No cloud provider SDKs.** The application has no dependency on AWS, Azure, or GCP SDKs.

The only infrastructure configuration is the SQL Server connection string (`OrdersConnectionString`) and the Kestrel URL (`hosting.json` → `http://localhost:5001`).

---

## 12. Third-Party Services & SaaS

| Service | Integration point | Notes |
|---|---|---|
| **Microsoft SQL Server** | EF Core SqlServer provider + Dapper + `System.Data.SqlClient` | Only external system. Connection via `OrdersConnectionString`. |
| **SMTP / Email** | `IEmailSender` → `EmailSender` (`Infrastructure/Emails/`) | Email sender is implemented but the SMTP server endpoint is not configured in any `appsettings` file — it is a stub awaiting real configuration. |

No payment processors, messaging brokers (no RabbitMQ, Azure Service Bus, Kafka), object storage, CDN, or analytics services.

---

## 13. Version Matrix

| Dependency | Version | Category | Project(s) |
|---|---|---|---|
| .NET Core / ASP.NET Core | 3.1 (`netcoreapp3.1`) | Runtime / Framework | All |
| .NET SDK | 3.1.301 | Build tooling | CI (`buildPipeline.yml`) |
| C# Language | 7.2 | Language | API, Infrastructure, Domain |
| `Autofac` | 4.9.4 | DI / IoC | Infrastructure |
| `Autofac.Extensions.DependencyInjection` | 5.0.1 | DI / IoC | API, Infrastructure |
| `Autofac.Extras.CommonServiceLocator` | 5.0.0 | DI / IoC | API, Infrastructure |
| `Dapper` | 2.0.30 | Data access | API, Application, Infrastructure, IntegrationTests |
| `FluentValidation` | 8.6.1 | Validation | API, Application |
| `Hellang.Middleware.ProblemDetails` | 3.1.0 | Error handling | API |
| `MediatR` | 8.0.0 | Mediator / CQRS | Domain, API (transitive) |
| `Microsoft.EntityFrameworkCore` | 3.1.0 | ORM | Infrastructure |
| `Microsoft.EntityFrameworkCore.SqlServer` | 3.1.0 | ORM / DB driver | Infrastructure |
| `Microsoft.Extensions.Configuration.UserSecrets` | 3.1.0 | Config / Secrets | API |
| `Microsoft.NET.Test.Sdk` | 16.2.0 | Testing | UnitTests, IntegrationTests |
| `Newtonsoft.Json` | 12.0.3 | Serialisation | Application, Infrastructure |
| `NSubstitute` | 4.2.1 | Mocking | UnitTests, IntegrationTests |
| `nunit` | 3.12.0 | Testing | UnitTests, IntegrationTests |
| `NUnit3TestAdapter` | 3.15.1 | Testing | UnitTests, IntegrationTests |
| `Quartz` | 3.0.7 | Scheduling | API (transitive), Infrastructure |
| `Serilog` | 2.9.0 | Logging | Infrastructure |
| `Serilog.Formatting.Compact` | 1.1.0 | Logging | API |
| `Serilog.Sinks.Console` | 3.1.1 | Logging | API |
| `Serilog.Sinks.RollingFile` | 3.3.0 | Logging | API |
| `Swashbuckle.AspNetCore` | 5.0.0-rc4 | API docs | API |
| `System.Data.SqlClient` | 4.5.1 | Data access | IntegrationTests |

---

## 14. Upgrade Considerations

### Critical / End-of-Life

| Item | Current in repo | Status | Notes |
|---|---|---|---|
| **.NET Core 3.1** | 3.1 | **EOL Dec 2022** | Receives no security patches. Immediate upgrade target. LTS options: .NET 8 (until Nov 2026) or .NET 9 (current). This is the single largest risk. |
| **`Swashbuckle.AspNetCore`** | 5.0.0-**rc4** | Pre-release in prod | RC build shipped into production code. Stable 5.x and 6.x have been available for years. |
| **`Serilog.Sinks.RollingFile`** | 3.3.0 | **Deprecated** | This package is no longer maintained. Rolling file functionality was merged into `Serilog.Sinks.File` (with `rollingInterval` option). Replace with `Serilog.Sinks.File ≥ 5.x`. |
| **`System.Data.SqlClient`** | 4.5.1 | **Superseded** | Microsoft's official recommendation since 2019 is `Microsoft.Data.SqlClient`. `System.Data.SqlClient` no longer receives feature updates. |

### Major Version Gaps (breaking changes expected on upgrade)

| Package | Repo version | Latest stable (Feb 2026) | Key breaking changes |
|---|---|---|---|
| `MediatR` | 8.0.0 | 12.x | Pipeline behaviour registration API changed in v9+; `ServiceFactory` delegate removed in v10+; namespace changes |
| `FluentValidation` | 8.6.1 | 11.x | Async validation API changes in v9; `IValidatorInterceptor` moved in v10; `CascadeMode` property deprecated in v11 |
| `Autofac` | 4.9.4 | 7.x | `RegisterAssemblyTypes` scanning behaviour changes; `BeginLifetimeScope` API updates |
| `Autofac.Extensions.DependencyInjection` | 5.0.1 | 9.x | Tied to Autofac core version; requires Autofac 6+ for v7+ |
| `Microsoft.EntityFrameworkCore` | 3.1.0 | 9.x | Many API changes across 5→6→7→8→9; owned entity handling, compiled queries, JSON column support, bulk operations API |
| `Newtonsoft.Json` | 12.0.3 | 13.x | Mostly additive; `NullValueHandling` behaviour edge cases |
| `Quartz` | 3.0.7 | 3.13.x | Still v3 major but 0.7 → 3.13 is a large minor gap; `IJobExecutionContext` API additions; DI integration improved significantly in 3.3+ |
| `Swashbuckle.AspNetCore` | 5.0.0-rc4 | 6.x | v6 requires .NET 6+; v5 stable is a safe interim step before full framework upgrade |

### Minor / Patch — Low Risk

| Package | Repo version | Notes |
|---|---|---|
| `Dapper` | 2.0.30 | Now at 2.1.x; mostly additive. Low breaking-change risk. |
| `NSubstitute` | 4.2.1 | Now at 5.x; minor API tweaks to argument matchers. |
| `nunit` | 3.12.0 | Now at 4.x; `Assert.That` fluent API mostly compatible. |
| `NUnit3TestAdapter` | 3.15.1 | Now at 4.x (required for NUnit 4). |
| `Microsoft.NET.Test.Sdk` | 16.2.0 | Now at 17.x. |
| `Serilog` | 2.9.0 | Now at 4.x; some sink API changes but core API stable. |

### Recommended Upgrade Path

1. **Immediate:** Replace `Serilog.Sinks.RollingFile` with `Serilog.Sinks.File ≥ 5.x` (no logic change, only package swap).
2. **Immediate:** Replace `System.Data.SqlClient` 4.5.1 with `Microsoft.Data.SqlClient ≥ 5.x` in `IntegrationTests`.
3. **Short term:** Pin `Swashbuckle.AspNetCore` to a stable 5.x release.
4. **Medium term:** Upgrade to `.NET 8` (LTS). This will force EF Core → 8.x, ASP.NET Core → 8.x, and will unlock upgrading all other packages to current major versions.
5. **After .NET upgrade:** Upgrade MediatR 8 → 12, FluentValidation 8 → 11, Autofac 4 → 7 (with Autofac.Extensions.DependencyInjection → 9), following each package's migration guide in sequence.
