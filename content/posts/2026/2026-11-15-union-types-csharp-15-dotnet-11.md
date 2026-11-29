---
title: "Union Types in C# 15 and .NET 11"
slug: union-types-csharp-15-dotnet-11
author: agriffard
pubDatetime: 2026-11-15T12:00:00Z
categories: [.NET]
tags: [C#]
description: "C# 15 adds union types to represent values that belong to several existing types, with pattern matching and type-safe construction."
---

C# 15 introduces union types, a new way to describe values that can belong to one of several types. Combined with pattern matching, unions make states and outcomes visible in the type system without requiring a dedicated hierarchy for every possible result.

Union types shipped with C# 15 and .NET 11 in November 2026. They are enabled by default for projects targeting `net11.0`; no preview language version is required.

## Declaring a union

A union declaration lists the types that are valid for it:

```csharp
public sealed record Product(int Id, string Name);
public sealed record NotFound(int Id);

public union LookupResult(Product, NotFound);
```

The compiler generates a representation that holds the active value. Each case can be implicitly converted to the union:

```csharp
LookupResult result = new Product(42, "Keyboard");
LookupResult missing = new NotFound(42);
```

Generic unions are also supported:

```csharp
public union Result<T>(T, Exception);
```

At runtime, a union is a struct with an object reference to the current value. Value-type cases are therefore boxed in the generated representation.

## Matching union cases

Use type patterns to inspect the active case:

```csharp
string message = result switch
{
    Product product => $"Found: {product.Name}",
    NotFound notFound => $"No product has id {notFound.Id}",
};
```

This is type matching, not only matching a fixed set of wrapper values. A union can combine unrelated existing types, and the declaration may add members such as methods or properties.

The body of a union cannot contain instance fields, auto-properties, or field-like events. It can contain instance methods and computed properties.

## Exhaustiveness and the default case

The compiler warns when a switch expression may not cover every case of a union. You can make the null state explicit:

```csharp
string Describe(LookupResult result) => result switch
{
    Product product => $"Found: {product.Name}",
    NotFound notFound => $"Missing: {notFound.Id}",
    null => "No result",
};
```

This explicit `null` arm matters. The generated default value of a union contains `null`, even when none of its declared cases is nullable. Adding a null arm protects code against default-union values and prevents a switch from throwing a `SwitchExpressionException`.

Prefer an explicit `null` case over `_` or a catch-all pattern. Catch-all patterns hide whether a future union case has been handled.

## Implicit conversions

Each union case converts implicitly to the union type. However, union conversions are not standard implicit conversions, and equally applicable cases can make a conversion ambiguous:

```csharp
public union Identifier(int, long);

Identifier value = 42;
```

In this example, `42` could conceptually fit multiple numeric cases. Use an explicit case construction or cast if the compiler reports ambiguity:

```csharp
Identifier value = (int)42;
```

User-defined implicit conversions take priority over union conversions.

## Pattern matching details

Patterns targeting union cases inspect the active value:

```csharp
if (result is Product { Name: "Keyboard" })
{
    // Handle a matching product.
}
```

Patterns that operate on the union instance itself, such as `var`, `_`, untyped property patterns, or list patterns, must be used carefully. They do not automatically inspect each possible case.

## Serialization with System.Text.Json

.NET 11 adds union support to `System.Text.Json`. By default, the serializer writes the active value without a union wrapper or discriminator:

```json
{
  "id": 42,
  "name": "Keyboard"
}
```

Deserialization classifies the JSON and attempts to select a union case. Ambiguous cases with the same JSON shape need custom logic or a custom union representation.

Union serialization also has limitations for polymorphic cases, nested unions, and `ReferenceHandler.Preserve`. Use isolated integration tests before relying on union-based JSON contracts across APIs or persisted files.

## A practical example

Suppose an HTTP endpoint may return a successful response or a well-known error:

```csharp
public sealed record User(int Id, string Name);
public sealed record UserNotFound(int Id);

public union UserLookup(User, UserNotFound);

public static IResult GetUser(UserLookup lookup) => lookup switch
{
    User user =>
        Results.Ok(user),
    UserNotFound notFound =>
        Results.NotFound(new { notFound.Id }),
    null =>
        Results.BadRequest("The lookup result was not initialized."),
};
```

The union makes two valid outcomes explicit at the method boundary. Callers cannot accidentally pass a completely unrelated type, and adding another case causes exhaustive pattern matching to warn.

## Custom union storage

For performance-sensitive code, C# 15 supports custom attributed classes or structs as unions. A custom type can provide `HasValue` and `TryGetValue` and avoid boxing value types in some scenarios.

The custom storage contract is not a simple container implementation: it must satisfy the compiler and runtime's assumptions about active values, consistency, and matching. Generated unions are the simpler and safer starting point.

## When to use unions

Unions fit small, closed sets of values passed through a boundary:

- Success and typed error outcomes
- JSON payload variants
- Parser results
- Small state machines
- Domain operations that deliberately exclude arbitrary implementations

They are less suited to large object hierarchies or scenarios where extensibility and polymorphism are the primary requirements. In those cases, records, abstract types, and interfaces may remain a better fit.

Union types are most valuable when they replace an `object`, unrelated overloads, or loosely related nullable values. They add type information without forcing every case into a shared inheritance hierarchy.

For more detail, consult the official C# 15 union documentation and the C# language proposal:

- [What's new in C# 15](https://learn.microsoft.com/dotnet/csharp/whats-new/csharp-15)
- [Union types language reference](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/union)
- [Union types tutorial](https://learn.microsoft.com/dotnet/csharp/whats-new/tutorials/unions)
- [System.Text.Json union support](https://learn.microsoft.com/dotnet/standard/serialization/system-text-json/union-types)
- [Union types language proposal](https://github.com/dotnet/csharplang/blob/main/proposals/csharp-15.0/unions.md)
- [.NET 11 release announcement](https://devblogs.microsoft.com/dotnet/announcing-dotnet-11/)
