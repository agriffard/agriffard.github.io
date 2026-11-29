---
title: "When to Use a Union Instead of an Interface or Inheritance"
slug: when-to-use-a-union-instead-of-interface-or-inheritance
author: agriffard
pubDatetime: 2026-11-29T13:00:00Z
categories: [Architecture]
tags: [C#, C# 15, .NET 11, Inheritance, Interfaces]
description: "Compare C# union types with interfaces and inheritance, and choose the right abstraction for closed variants, shared behavior, and extensible models."
---

C# 15 union types give us a third important modeling option alongside interfaces and inheritance.

They solve a similar problem—working with several related forms—but from a different perspective:

- **An interface** defines behavior that any implementation can provide.
- **Inheritance** defines an "is-a" relationship and can share implementation.
- **A union** enumerates the known forms that a value may have.

The question is not which abstraction is most powerful. It is which relationship the application is modeling.

## The core distinction

An interface answers:

> What operations can this value support?

Inheritance answers:

> Which implementation and behavior does this type derive from?

A union answers:

> Which complete set of values may this value contain?

This distinction is easiest to see with a payment workflow.

An interface is appropriate when the application only needs a payment operation:

```csharp
public interface IPayment
{
    Task<PaymentResult> PayAsync(
        Money amount,
        CancellationToken cancellationToken);
}
```

A union is appropriate when the application must distinguish the actual kinds of payment:

```csharp
public sealed record CreditCard(string LastFourDigits);
public sealed record BankTransfer(string Iban);
public sealed record Invoice(string CustomerReference);

public union PaymentMethod(CreditCard, BankTransfer, Invoice);
```

The first model opens the system to new implementations. The second explicitly describes what the system knows.

## Use unions for closed variants

Unions are strongest when the set of cases is deliberately closed and all call sites need to understand it.

For example:

```csharp
public sealed record Downloaded(byte[] Content);
public sealed record DownloadFailed(HttpStatusCode StatusCode);
public sealed record DownloadCancelled;

public union DownloadResult(
    Downloaded,
    DownloadFailed,
    DownloadCancelled);
```

The result can now be matched exhaustively:

```csharp
string Describe(DownloadResult result) => result switch
{
    Downloaded downloaded =>
        $"Received {downloaded.Content.Length} bytes",
    DownloadFailed failed =>
        $"Download failed with HTTP {(int)failed.StatusCode}",
    DownloadCancelled =>
        "Download was cancelled",
    null =>
        "The result was not initialized"
};
```

Adding a new download result produces a warning in switch expressions that are no longer exhaustive. That is useful when the application must deliberately handle a new outcome.

Use a union when adding a variant should be a code-review-visible change across all consumers.

## Use interfaces for open behavior

An interface is preferable when implementation is intentionally open.

For example, a notification application may support email, SMS, push, and future channels:

```csharp
public interface INotificationChannel
{
    Task SendAsync(
        Notification notification,
        CancellationToken cancellationToken);
}
```

New implementations do not require changing every consumer:

```csharp
public sealed class EmailChannel : INotificationChannel
{
    public Task SendAsync(
        Notification notification,
        CancellationToken cancellationToken)
    {
        // Send the email.
        return Task.CompletedTask;
    }
}
```

The consumer depends on behavior, not on a finite list of channel classes:

```csharp
public sealed class NotificationSender
{
    private readonly INotificationChannel _channel;

    public NotificationSender(INotificationChannel channel)
    {
        _channel = channel;
    }

    public Task SendAsync(
        Notification notification,
        CancellationToken cancellationToken)
    {
        return _channel.SendAsync(notification, cancellationToken);
    }
}
```

Use an interface when the system should accept implementations it does not know today.

## Use inheritance for shared identity and implementation

Inheritance makes sense when derived types are genuinely members of a family and share identity and behavior.

```csharp
public abstract class Account
{
    public Guid Id { get; protected init; }

    public abstract decimal ApplyInterest(decimal balance);
}

public sealed class SavingsAccount : Account
{
    public override decimal ApplyInterest(decimal balance)
    {
        return balance * 1.02m;
    }
}

public sealed class CheckingAccount : Account
{
    public override decimal ApplyInterest(decimal balance)
    {
        return balance;
    }
}
```

Every savings account and checking account is an account. They share identity and inherited rules, and code can operate on the common base type.

Inheritance becomes a poor default when it is used only to share utility behavior or to create artificial families of unrelated types.

Prefer composition or interfaces when the relationship is "can do this" instead of "is this kind of thing."

## Union versus interface

Both unions and interfaces can represent alternatives, but they emphasize different concerns.

| Question | Union | Interface |
|---|---|---|
| Are variants known at compile time? | Yes | Usually no |
| Is new implementation expected? | No or rarely | Yes |
| Is exhaustive matching useful? | Yes | Not normally |
| Do variants share behavior? | Optional | Required by the contract |
| Is polymorphism open? | No | Yes |
| Is a type family easier to inspect? | Yes | Through implementations |

Consider an API result:

```csharp
public union ApiResult<T>(T, ValidationProblem, ServiceUnavailable);
```

This describes the complete set of possible outcomes for a particular operation.

An interface:

```csharp
public interface IValidator
{
    Task<ValidationResult> ValidateAsync(
        object value,
        CancellationToken cancellationToken);
}
```

allows several implementations of validation. The union describes what validation may return; the interface describes how validation may be performed.

## Union versus inheritance

Inheritance assumes that derived types extend a common model.

```csharp
public abstract record Shape;

public sealed record Circle(double Radius) : Shape;
public sealed record Rectangle(double Width, double Height) : Shape;
```

This model is open unless sealed at another point. A future plugin or library can introduce another `Shape`.

A union is closed:

```csharp
public union Shape(Circle, Rectangle);
```

Using an existing union avoids inventing a base type for unrelated result values:

```csharp
public sealed record Circle(double Radius);
public sealed record Rectangle(double Width, double Height);
```

The union type owns the closed set. The individual types do not need to inherit from a marker class or implement a marker interface.

Inheritance can be better when a base type owns common invariants and behavior:

```csharp
public abstract class Document
{
    public Guid Id { get; protected init; }
    public DateTimeOffset CreatedAt { get; protected init; }

    public abstract string GetContent();
}
```

A union can be better when the types are semantically independent and only need to appear as alternative cases.

## Combining union types and interfaces

The abstractions are compatible.

A union case can implement an interface:

```csharp
public interface IMessage
{
    string Body { get; }
}

public sealed record TextMessage(string Body) : IMessage;
public sealed record ImageMessage(string Url) : IMessage;

public union Message(TextMessage, ImageMessage);
```

The union gives callers an exhaustive list of concrete variants. The interface gives shared behavior where needed.

This is useful when:

- variants are closed;
- variants share only a few operations;
- different code handles the variants differently;
- common code consumes them through an abstraction.

Avoid adding an interface only because all union cases happen to share a property. A union may already make the type relationship clearer.

## Combining union types and inheritance

A union can contain derived or unrelated types:

```csharp
public abstract class PaymentError;

public sealed class DeclinedError : PaymentError;
public sealed class InvalidAccountError : PaymentError;

public union PaymentResult(
    PaymentCompleted,
    DeclinedError,
    InvalidAccountError);
```

Inheritance can model a family of payment errors. The union models the complete operation result.

The two layers answer different questions:

```text
PaymentResult
├── Completed
└── PaymentError
    ├── Declined
    └── Invalid account
```

This is not a hierarchy for every possible payment outcome. It is a hierarchy where it represents a real shared family.

## When unions are a poor fit

A union is difficult to use when the set of implementations is open:

```csharp
public union DataSource(SqlServer, PostgreSql, ???);
```

The question mark is important. Plugins, packages, extensions, and third-party implementations require openness.

Avoid unions when:

- third parties must add implementations;
- variants are discovered at runtime;
- the list is likely to grow continuously;
- callers only need shared behavior;
- serialization becomes the primary model rather than domain semantics;
- a common base type already owns stable shared behavior.

An interface or class hierarchy may be a better fit than forcing every future implementation into a central declaration.

## When interfaces are a poor fit

Interfaces can hide the fact that a method is really handling several distinct outcomes.

Compare:

```csharp
public interface ILookupResult
{
}

public sealed class FoundResult : ILookupResult;
public sealed class MissingResult : ILookupResult;
public sealed class InvalidQueryResult : ILookupResult;
```

The interface communicates almost nothing. Callers still need to test the implementation type or expose members on the interface.

A union communicates all three alternatives directly:

```csharp
public union LookupResult(
    Found,
    Missing,
    InvalidQuery);
```

Do not introduce an empty marker interface or a large interface that forces every implementation to support unrelated operations.

## A decision checklist

Choose a union when:

- the variants are known and finite;
- new variants should require consumer review;
- callers need exhaustive handling;
- variants do not share a meaningful implementation;
- the operation has a closed set of outcomes.

Choose an interface when:

- implementations are open;
- behavior is the primary concern;
- consumers should not know concrete types;
- dependency replacement or test doubles are required;
- extension by third-party code is expected.

Choose inheritance when:

- derived types are genuine members of a family;
- common state or implementation belongs on the base type;
- polymorphic behavior is part of an established hierarchy;
- substitutability is guaranteed.

## A practical example

An order workflow may combine all three:

```csharp
public interface IOrderCalculator
{
    Money Calculate(Order order);
}

public abstract class OrderDiscount
{
    public abstract Money Apply(Money total);
}

public sealed record DiscountApplied(OrderDiscount Discount);
public sealed record DiscountRejected(string Reason);

public union DiscountResult(DiscountApplied, DiscountRejected);
```

- `IOrderCalculator` allows open calculator implementations.
- `OrderDiscount` models one shared family with polymorphic behavior.
- `DiscountResult` describes the closed outcome of applying a discount.

Each abstraction models a different kind of relationship.

## Conclusion

Union types do not replace interfaces or inheritance.

They are useful when the code needs to enumerate a known set of possible values and ensure that all cases are handled. Interfaces are useful when behavior must remain open to implementations. Inheritance is useful when derived types share identity, state, or implementation in a genuine hierarchy.

Before choosing, state the relationship in plain language:

- **Can be implemented by...** suggests an interface.
- **Is a kind of...** suggests inheritance.
- **Must be one of...** suggests a union.

That sentence is often a better architecture decision than a diagram.
