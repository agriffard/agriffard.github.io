---
title: "Domain-Driven Design in a Small .NET Application"
slug: domain-driven-design-in-a-small-net-application
author: agriffard
pubDatetime: 2026-10-30T12:00:00Z
categories: [Architecture]
tags: [DDD, CSharp, .NET, DomainModeling]
description: "A practical guide to applying Domain-Driven Design selectively in a small .NET application without adding ceremony or premature abstractions."
draft: true
---

Domain-Driven Design is often presented as an architecture for large distributed systems. It can therefore look disproportionate in a small .NET application.

That is a misunderstanding of the most useful part of DDD. The central idea is not to create dozens of projects and patterns. It is to make the language and rules of a business domain explicit in code.

A small application can use DDD without bounded-context maps, distributed integration, or a full four-layer architecture. It can use a few precise types, consistent language, and explicit invariants.

## Start with the problem, not the patterns

Consider a small application that manages library loans.

The first implementation might look like this:

```csharp
public sealed class Loan
{
    public Guid Id { get; set; }
    public Guid BookId { get; set; }
    public Guid MemberId { get; set; }
    public DateTimeOffset DueDate { get; set; }
    public bool Returned { get; set; }
}
```

The type contains data, but it does not describe the rules of lending. The application code must know that a loan can only be returned once and that the due date must be meaningful.

```csharp
var loan = await db.Loans.FindAsync(id);
loan.Returned = true;
await db.SaveChangesAsync();
```

This is data modeling. It is not a complete domain model.

## Identify the ubiquitous language

The first DDD step is to establish vocabulary with the people who understand the process.

In our example, important terms might be:

- **Loan**: the borrowing of a specific copy by a member;
- **Renewal**: extending an active loan;
- **Overdue**: a loan whose due date has passed;
- **Return**: closing an active loan;
- **Member**: a person permitted to borrow books;
- **Copy**: a borrowable physical book.

Some terms that seem harmless can hide distinctions. A book and a copy are not the same concept. A member and an account are not necessarily the same concept.

The code should use these terms rather than generic names such as `Process`, `Status`, or `Record`.

```csharp
public sealed class Loan
{
    public Guid Id { get; private set; }
    public CopyId CopyId { get; private set; }
    public MemberId MemberId { get; private set; }
    public DateTimeOffset DueDate { get; private set; }
    public bool IsReturned { get; private set; }

    // Domain methods and invariants.
}
```

The names do not create correctness alone, but they prevent the implementation from drifting away from the language of the domain.

## Use small value objects

Primitive types are convenient but can accept invalid combinations.

```csharp
public async Task RenewLoan(
    Guid loanId,
    Guid memberId,
    int days,
    CancellationToken cancellationToken)
{
    // Is memberId the current member?
    // Is days a valid renewal period?
}
```

`Guid`, `string`, and `int` represent types, but they do not represent meaning.

In a small application, a few value objects can make the model safer:

```csharp
public readonly record struct LoanId(Guid Value);

public readonly record struct MemberId(Guid Value);

public readonly record struct CopyId(Guid Value);

public readonly record struct LoanPeriod
{
    public int Days { get; }

    private LoanPeriod(int days)
    {
        Days = days;
    }

    public static LoanPeriod Create(int days)
    {
        if (days is < 1 or > 30)
        {
            throw new DomainException(
                "A loan period must contain between 1 and 30 days.");
        }

        return new LoanPeriod(days);
    }
}
```

Not every primitive needs a wrapper. Introducing a value object is justified when a value has invariants, meaning, or a high risk of accidental substitution.

For example, an order ID and a customer ID should not be accidentally exchanged. Two integer quantities may also need validation.

## Move invariants into domain behavior

An invariant is a rule that must always remain true.

In the library example:

- a loan cannot be returned twice;
- a loan may not be renewed after it is overdue;
- a due date may not come before the loan date;
- a renewal must not exceed the allowed period;
- only an active loan can be returned.

Put these rules on the domain types that own them:

```csharp
public sealed class Loan
{
    public LoanId Id { get; private set; }
    public CopyId CopyId { get; private set; }
    public MemberId MemberId { get; private set; }
    public DateTimeOffset BorrowedAt { get; private set; }
    public DateTimeOffset DueDate { get; private set; }
    public DateTimeOffset? ReturnedAt { get; private set; }

    private Loan(
        LoanId id,
        CopyId copyId,
        MemberId memberId,
        DateTimeOffset borrowedAt,
        LoanPeriod period)
    {
        Id = id;
        CopyId = copyId;
        MemberId = memberId;
        BorrowedAt = borrowedAt;
        DueDate = borrowedAt.AddDays(period.Days);
    }

    public static Loan Create(
        CopyId copyId,
        MemberId memberId,
        LoanPeriod period,
        DateTimeOffset now)
    {
        return new Loan(
            new LoanId(Guid.NewGuid()),
            copyId,
            memberId,
            now,
            period);
    }

    public void Renew(LoanPeriod period, DateTimeOffset now)
    {
        if (ReturnedAt is not null)
        {
            throw new DomainException(
                "A returned loan cannot be renewed.");
        }

        if (now > DueDate)
        {
            throw new DomainException(
                "An overdue loan cannot be renewed.");
        }

        DueDate = now.AddDays(period.Days);
    }

    public void Return(DateTimeOffset now)
    {
        if (ReturnedAt is not null)
        {
            throw new DomainException(
                "The loan has already been returned.");
        }

        ReturnedAt = now;
    }

    public bool IsOverdue(DateTimeOffset now)
    {
        return ReturnedAt is null && now > DueDate;
    }
}
```

Not every application needs immutable entities or no setters. The important change is that state-changing operations describe domain intentions and enforce domain rules.

## Favor factories and explicit construction

A public parameterless entity constructor is often an invitation to create an invalid object.

Factories make valid construction explicit:

```csharp
var loan = Loan.Create(
    copyId,
    memberId,
    LoanPeriod.Create(14),
    timeProvider.GetUtcNow());
```

Persistence frameworks may still need construction support, especially for entity frameworks that materialize types. In that case, keep the public API narrow and map persisted values through the infrastructure rather than allowing domain mutations everywhere.

## Use domain exceptions carefully

Domain exceptions communicate that an operation violated a rule.

```csharp
public sealed class DomainException : Exception
{
    public DomainException(string message)
        : base(message)
    {
    }
}
```

Not every domain failure is exceptional. An invalid search, missing resource, or common conflict may be better represented as a result:

```csharp
public readonly record struct Result<T>
{
    public bool IsSuccess { get; }
    public T? Value { get; }
    public string? Error { get; }

    private Result(bool isSuccess, T? value, string? error)
    {
        IsSuccess = isSuccess;
        Value = value;
        Error = error;
    }

    public static Result<T> Success(T value) =>
        new(true, value, null);

    public static Result<T> Failure(string error) =>
        new(false, default, error);
}
```

The application needs a consistent policy. Exceptional state can be used for violations the caller was not expected to handle; result types can expose predictable workflow failures.

## Aggregates should be small

An aggregate is a cluster of domain objects changed as a unit.

In the library example, `Loan` is a reasonable aggregate. The loan owns its renewals and return state. The copy may remain a separate aggregate.

A small aggregate:

- has one entry point;
- protects its invariant;
- references other aggregates by identity;
- avoids loading an entire object graph for one operation.

Do not turn an entire application or database model into one aggregate.

```csharp
public sealed class Member
{
    public MemberId Id { get; private set; }
    public int ActiveLoanCount { get; private set; }
}
```

If the number of active loans has to remain consistent with the loan aggregate, updating both must account for concurrency and transaction boundaries. In a small application, a database transaction may enforce this consistently.

The aggregate is therefore a consistency decision, not simply a folder for closely related classes.

## Define a repository for intent

A repository should expose domain operations rather than a generic data API.

```csharp
public interface ILoanRepository
{
    Task<Loan?> GetAsync(
        LoanId id,
        CancellationToken cancellationToken);

    Task SaveAsync(
        Loan loan,
        CancellationToken cancellationToken);
}
```

This is preferable to exposing a general `GetAllAsync` method for every operation if the application only uses that repository for specific use cases.

The repository interface belongs near the application or domain boundary. Its implementation belongs in infrastructure.

## Keep application services thin

Application code coordinates:

1. loading an aggregate;
2. validating or resolving the command;
3. invoking domain behavior;
4. saving the result;
5. publishing an integration event if required.

```csharp
public sealed class RenewLoanHandler
{
    private readonly ILoanRepository _loans;
    private readonly TimeProvider _timeProvider;

    public RenewLoanHandler(
        ILoanRepository loans,
        TimeProvider timeProvider)
    {
        _loans = loans;
        _timeProvider = timeProvider;
    }

    public async Task<Result<Guid>> HandleAsync(
        RenewLoanCommand command,
        CancellationToken cancellationToken)
    {
        var loan = await _loans.GetAsync(
            new LoanId(command.LoanId),
            cancellationToken);

        if (loan is null)
        {
            return Result<Guid>.Failure("Loan was not found.");
        }

        try
        {
            loan.Renew(
                LoanPeriod.Create(command.Days),
                _timeProvider.GetUtcNow());
        }
        catch (DomainException exception)
        {
            return Result<Guid>.Failure(exception.Message);
        }

        await _loans.SaveAsync(loan, cancellationToken);

        return Result<Guid>.Success(loan.Id.Value);
    }
}
```

The handler does not decide whether a loan may be renewed. The loan decides. The handler coordinates the workflow.

## Domain events communicate changes

A domain event describes something meaningful that has happened:

```csharp
public sealed record LoanReturned(
    LoanId LoanId,
    CopyId CopyId,
    MemberId MemberId,
    DateTimeOffset ReturnedAt);
```

The event can trigger availability updates, notifications, or reporting. It does not need to execute infrastructure itself.

In a small application, in-process events are often sufficient. An outbox table and external message broker are justified only when the application has a real integration or durability requirement.

## Use bounded contexts selectively

A bounded context limits the meaning of a term.

The word "member" can mean:

- a borrowing customer in the library context;
- an account holder in a billing context;
- an organization participant in an identity context.

Small applications do not need a separate context for every concept. They do need to stop using a shared model when meanings conflict.

For a small library application, separate models may exist for:

- **Catalog**: title, author, copy, and availability;
- **Borrowing**: loan, member eligibility, and return;
- **Billing**: fees and payments.

The contexts can remain in one deployable application. DDD does not require microservices.

## Organize code around meaning

A lightweight structure can look like this:

```text
src/
  Library/
    Catalog/
      Copy.cs
      CopyRepository.cs
    Borrowing/
      Loan.cs
      LoanId.cs
      RenewLoanHandler.cs
      ILoanRepository.cs
    Billing/
      Fee.cs
      Payment.cs
  Library.Infrastructure/
  Library.Api/
```

The exact folder structure matters less than consistent boundaries and meaning.

Prefer domain and use-case names over technical layers such as `Services`, `Managers`, and `Helpers`.

## What DDD does not require

For a small application, DDD does not necessarily require:

- microservices;
- CQRS for every operation;
- event sourcing;
- a separate domain project;
- a repository for every entity;
- a complex dependency graph;
- DTOs for every method;
- a framework-specific domain model.

Adding these patterns before the problem demonstrates the need is usually architectural work for its own sake.

## How to start safely

Use a progressive approach:

1. Identify a few core domain terms.
2. Move the most important rules out of controllers.
3. Introduce one or two meaningful value objects.
4. Create explicit domain operations.
5. Add tests around invariants.
6. Extract interfaces only for infrastructure or behavior that varies.
7. Split models when their meanings diverge.

The next likely change should be easier after each step. If it is not, the added abstraction is probably not earning its cost.

## Conclusion

Domain-Driven Design is useful in a small .NET application when it improves the expression of business rules.

The goal is not to make the code look sophisticated. It is to make valid states easier to represent, invalid operations harder to execute, and the ubiquitous language visible in the implementation.

A few strong domain types, one or two small aggregates, explicit application workflows, and consistent language often provide more value than a large architecture diagram.
