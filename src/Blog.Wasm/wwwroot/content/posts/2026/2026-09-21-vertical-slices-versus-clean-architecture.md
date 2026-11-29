---
title: "Vertical Slices versus Clean Architecture"
slug: vertical-slices-versus-clean-architecture
author: agriffard
pubDatetime: 2026-09-21T12:00:00Z
categories: [Architecture]
tags: [CleanArchitecture, VerticalSlices, Design]
description: "Compare vertical slice architecture and Clean Architecture, understand their tradeoffs, and learn how to combine them in a maintainable .NET application."
---

Teams often treat **vertical slices** and **Clean Architecture** as competing approaches. They solve different problems.

Clean Architecture organizes code around dependency rules and stable domain boundaries. A vertical slice organizes code around a feature and keeps its request, validation, behavior, and persistence together. They are not mutually exclusive: the real choice is how much structure a feature needs and how each boundary evolves.

## Clean Architecture

Clean Architecture separates an application into concentric layers:

```text
Presentation
Application
Domain
Infrastructure
```

Dependencies point toward the domain. Infrastructure depends on application abstractions, and the presentation layer depends on application use cases.

A typical request flow may look like this:

```text
Controller -> Application Service -> Domain -> Repository Interface
                                             ^
                                             |
                                     Infrastructure
```

For example:

```csharp
public interface ICustomerRepository
{
    Task<Customer?> FindAsync(
        Guid id,
        CancellationToken cancellationToken);
}

public sealed class GetCustomerHandler
{
    private readonly ICustomerRepository _customers;

    public GetCustomerHandler(ICustomerRepository customers)
    {
        _customers = customers;
    }

    public async Task<Customer?> HandleAsync(
        Guid id,
        CancellationToken cancellationToken)
    {
        return await _customers.FindAsync(id, cancellationToken);
    }
}
```

The infrastructure project can implement `ICustomerRepository` with Entity Framework, Dapper, or another data access technology.

### Benefits

- Dependencies remain explicit.
- Domain code stays independent from frameworks and databases.
- Shared business rules can be reused across use cases.
- Substituting infrastructure is straightforward.
- The architecture communicates a consistent organization.

### Costs

- A single feature crosses several folders and projects.
- Small changes can require edits in handlers, interfaces, implementations, DTOs, mappings, and controllers.
- Teams can create abstractions before they understand what varies.
- The application can be harder to navigate in a large repository.
- Boilerplate can obscure the actual behavior.

Clean Architecture is valuable when a domain is complex, infrastructure changes are likely, or several applications must share stable business rules.

## Vertical slice architecture

A vertical slice contains all the code required for one feature:

```text
Features/
  Customers/
    Create/
      CreateCustomer.cs
      CreateCustomerTests.cs
    GetById/
      GetCustomer.cs
      GetCustomerTests.cs
    List/
      ListCustomers.cs
      ListCustomersTests.cs
```

Each feature owns its command or query, validation, handler, and response. Features can use shared abstractions, but they do not have to share one large application service.

```csharp
public sealed record GetCustomerQuery(Guid Id);

public sealed record GetCustomerResponse(
    Guid Id,
    string Name,
    string Email);

public sealed class GetCustomerHandler
{
    private readonly AppDbContext _db;

    public GetCustomerHandler(AppDbContext db)
    {
        _db = db;
    }

    public async Task<GetCustomerResponse?> HandleAsync(
        GetCustomerQuery query,
        CancellationToken cancellationToken)
    {
        return await _db.Customers
            .Where(customer => customer.Id == query.Id)
            .Select(customer => new GetCustomerResponse(
                customer.Id,
                customer.Name,
                customer.Email))
            .SingleOrDefaultAsync(cancellationToken);
    }
}
```

In ASP.NET Core, the endpoint can call the handler directly or dispatch it through a mediator:

```csharp
app.MapGet("/customers/{id:guid}", async (
    Guid id,
    GetCustomerHandler handler,
    CancellationToken cancellationToken) =>
{
    var customer = await handler.HandleAsync(
        new GetCustomerQuery(id),
        cancellationToken);

    return customer is null
        ? Results.NotFound()
        : Results.Ok(customer);
});
```

### Benefits

- The complete behavior of a feature is easy to locate.
- A developer usually does not need to understand unrelated features.
- Response-specific models avoid unnecessary coupling.
- Changes remain contained inside one slice.
- New features can follow an established but small template.

### Costs

- Similar logic can be duplicated across slices.
- Database access can become inconsistent.
- Domain rules can move into handlers when no discipline is applied.
- Shared behavior needs an explicit extraction strategy.
- Too many small files can appear disorganized without naming conventions.

Vertical slices are especially effective for CRUD, APIs, workflows, and applications where product features change independently.

## The same feature in each style

Suppose the application must return the details of a customer for an order screen.

In Clean Architecture, the code is usually organized by technical role:

```text
Domain/
  Customer.cs
Application/
  Customers/
    GetCustomerQuery.cs
    GetCustomerHandler.cs
    ICustomerRepository.cs
Infrastructure/
  CustomerRepository.cs
Presentation/
  CustomersController.cs
```

In vertical slices, the code is usually organized by use case:

```text
Features/
  Customers/
    GetCustomer/
      GetCustomerQuery.cs
      GetCustomerHandler.cs
      GetCustomerResponse.cs
      GetCustomerEndpoint.cs
      GetCustomerTests.cs
```

The first organization optimizes for dependency direction and reuse. The second optimizes for feature isolation and implementation speed.

## When vertical slices are a better fit

Choose a vertical slice approach when:

- A feature is the unit of planning and delivery.
- The team spends more time changing features than swapping frameworks.
- Multiple features have different workflows or response models.
- The application has a small or growing domain model.
- The team needs to add many endpoints or use cases quickly.

Vertical slices do not forbid abstractions. They delay them until duplication or a cross-cutting concern is proven.

## When Clean Architecture is a better fit

Choose Clean Architecture when:

- The domain contains complex rules.
- Business behavior must be independent of delivery and persistence technologies.
- Several entry points share the same application services.
- Infrastructure changes are frequent or foreseeable.
- Stability and explicit dependency direction are more important than local convenience.

A clean domain model can be used inside a vertical slice. It is not necessary to replace clean domain boundaries with a handler that calls the database directly.

## Combining the approaches

The most practical architecture often combines the organization of vertical slices with the dependency discipline of Clean Architecture:

```text
src/
  Domain/
  Application/
    Abstractions/
    Features/
      Customers/
        Get/
        Create/
        Archive/
  Infrastructure/
  Web/
```

Each feature can contain its command or query and handler, while the domain and infrastructure boundaries remain explicit.

```csharp
public interface ICustomerWriter
{
    Task AddAsync(Customer customer, CancellationToken cancellationToken);
}

public sealed class CreateCustomerHandler
{
    private readonly ICustomerWriter _customers;

    public CreateCustomerHandler(ICustomerWriter customers)
    {
        _customers = customers;
    }

    public async Task<Guid> HandleAsync(
        CreateCustomerCommand command,
        CancellationToken cancellationToken)
    {
        var customer = Customer.Create(command.Name, command.Email);

        await _customers.AddAsync(customer, cancellationToken);

        return customer.Id;
    }
}
```

The feature remains independent, but domain creation and persistence remain behind meaningful boundaries.

## Avoiding false choices

Several popular rules should not be treated as architecture itself:

- Controllers do not determine whether a design is clean.
- Direct database access does not automatically make it a vertical-slice application.
- Moving every interface into a separate folder does not improve dependency direction.
- Sharing every DTO does not create reusable domain behavior.
- Adding CQRS to every operation does not make a system more maintainable.

Architecture should reduce the cost of change. The right structure is the one that makes the next likely change easier to understand and test.

## A practical decision framework

Ask the following questions before choosing a structure:

1. How large is the domain?
2. What is likely to change: features, frameworks, or business rules?
3. Are read and write models genuinely different?
4. How independent are feature teams?
5. Is direct infrastructure access acceptable in selected application code?
6. Can the team maintain one consistent set of boundaries?

For a new ASP.NET Core application, a useful starting point is:

- Start with vertical slices.
- Keep domain rules in explicit types.
- Define interfaces for infrastructure only when swapping or testing requires it.
- Extract shared slices only after repeated duplication appears.
- Preserve dependency direction inside the application.

Do not design for every possible future change. Design enough that adding the second and third feature reveals a pattern rather than forcing every feature into it.

## Conclusion

Clean Architecture and vertical slices do not represent opposite ends of a spectrum. Clean Architecture describes **dependency direction** and **domain boundaries**. Vertical slices describe **feature organization** and **request flow**.

A well-designed application can use both: vertical slices for localizing use cases and clean boundaries for protecting domain behavior and infrastructure.
