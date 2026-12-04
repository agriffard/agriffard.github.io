---
title: "What Changed in .NET 11: A Practical Developer Overview"
slug: what-changed-in-dotnet-11-practical-overview
author: agriffard
pubDatetime: 2026-11-11T12:00:00Z
categories: [.NET]
tags: [.NET 11, CSharp, ASP.NET Core, SDK]
description: "A practical guide to the .NET 11 runtime, SDK, ASP.NET Core, Blazor, Native AOT, security, and migration changes that matter to application developers."
featured: true
---

.NET 11 became generally available on November 10, 2026. It is a standard-term support release with two years of support, so teams can use it in applications but should plan a later migration sooner than they would for an LTS release.

The release contains more than one category of change. Some features are stable and ready for normal use. Others are experimental or preview, even though the .NET 11 release itself is supported.

This overview concentrates on changes that affect application code, deployment, and migration.

## Start with the target framework

The first migration step is normally to update the SDK and target framework:

```xml
<TargetFramework>net11.0</TargetFramework>
```

With `global.json`, pin an SDK when the repository needs reproducible builds:

```json
{
  "sdk": {
    "version": "11.0.100",
    "rollForward": "latestPatch"
  }
}
```

Update Microsoft extension, ASP.NET Core, Entity Framework Core, and testing packages to compatible 11.0 releases. Package and framework versions should then be validated as a set, not upgraded piecemeal.

The main migration sequence is:

1. Install and pin .NET 11.
2. Retarget projects.
3. Update framework-aligned packages.
4. Build and test against the new runtime.
5. Run representative benchmarks.
6. Review breaking changes.
7. Validate deployment hosts and containers.

The official [.NET 11 release announcement](https://devblogs.microsoft.com/dotnet/announcing-dotnet-11/) and [.NET 11 compatibility index](https://learn.microsoft.com/dotnet/core/compatibility/11) are useful starting points.

## Runtime performance improvements

The runtime includes JIT improvements in:

- bounds-check elimination;
- devirtualization;
- redundant branch removal;
- constant folding;
- SIMD cost modeling;
- `Math.BigMul` performance.

Native AOT also benefits from improved interface dispatch and shared helpers that reduce generated call-site code.

These changes can improve real applications, but they do not guarantee a measurable gain. Compare before and after with representative workloads:

```text
Baseline p95: 84 ms
.NET 11 p95: 79 ms
Memory: similar
Result: modest improvement
```

Do not migrate a production environment based only on microbenchmarks. Measure the application's endpoints, serialization, database access, startup, memory, and p95 or p99 latency.

The [.NET 11 runtime overview](https://learn.microsoft.com/dotnet/core/whats-new/dotnet-11/runtime) documents the runtime changes and hardware requirements.

## Updated hardware requirements

.NET 11 raises the minimum x86/x64 requirement to x86-64-v2. Windows Arm64 deployments require Arm64 LSE support.

ReadyToRun-style deployment targets can require hardware beyond the minimum runtime baseline. This matters for:

- older virtual machines;
- development images;
- container hosts;
- build agents;
- cloud autoscaling groups.

Before deploying, verify the CPU feature set for the actual image and host. A container using a compatible SDK does not guarantee that every deployment node can execute the published runtime.

## Runtime Async remains preview

.NET 11 includes Runtime Async work for applications that need to reduce managed async overhead and improve live execution stacks.

Runtime Async is opt-in:

```xml
<PropertyGroup>
  <Features>runtime-async=on</Features>
</PropertyGroup>
```

It can be disabled explicitly:

```xml
<PropertyGroup>
  <UseRuntimeAsync>false</UseRuntimeAsync>
</PropertyGroup>
```

The feature remained preview in the November 11 timeframe. It should not be enabled in an application library without compatibility testing in the hosting application.

Test debugger stacks, exception handling, cancellation, third-party async APIs, source-link tooling, and profiler integration. Async behavior that passes unit tests can still fail to integrate correctly with deployment diagnostics.

## SDK and CLI improvements

The .NET 11 SDK adds several practical workflow improvements.

File-based applications support additional includes and references:

```csharp
#:include helpers.cs
#:include ./libs/MyLibrary.dll
```

Environment variables can be supplied directly:

```bash
dotnet run -e ASPNETCORE_ENVIRONMENT=Development -e LOG_LEVEL=Debug
```

Solution filter support is useful in larger repositories:

```bash
dotnet new slnf --parent-solution MySolution.slnx --name Tests
dotnet sln Tests.slnf add tests/Tests/Tests.csproj
```

The SDK also contains native hosting improvements and an MSBuild server to reduce repeated startup overhead. These behaviors can be disabled for troubleshooting:

```text
DOTNET_CLI_ENABLEAOT=false
DOTNET_CLI_USE_MSBUILD_SERVER=false
MSBUILDUSESERVER=0
```

Microsoft.Testing.Platform users gain run-level controls such as test timeouts and failed-test limits:

```bash
dotnet test --timeout 90s
dotnet test --maximum-failed-tests 5
```

These options are MTP-specific. Do not assume that every VSTest-only argument is supported.

The [.NET 11 SDK release notes](https://learn.microsoft.com/dotnet/core/whats-new/dotnet-11/sdk) cover these additions and the expected CLI behavior.

## ASP.NET Core 11

ASP.NET Core 11 adds async validation for Minimal APIs and Blazor forms.

The framework can now coordinate validation implementations that use asynchronous dependencies:

```csharp
app.MapPost("/accounts", async (
    AccountRequest account,
    IAccountValidator validator) =>
{
    var result = await validator.ValidateAsync(account);

    return result.IsValid
        ? Results.Ok()
        : Results.ValidationProblem(result.Errors);
});
```

The exact API available for the implementation should be verified against the [.NET 11 ASP.NET Core release notes](https://learn.microsoft.com/aspnet/core/release-notes/aspnetcore-11).

## OpenAPI 3.2 is the default

ASP.NET Core 11 defaults OpenAPI generation to OpenAPI 3.2.

Applications that require 3.1 must explicitly select it. `Microsoft.OpenApi` moved to a 3.x API in the ecosystem, so custom transformers and package integrations may require migration.

A service should verify:

- generated document shape;
- SDK compatibility;
- transformer behavior;
- client generation;
- existing JSON examples;
- API metadata annotations.

Do not assume that a generated document is compatible simply because the application builds.

The [.NET 11 ASP.NET Core migration guide](https://learn.microsoft.com/aspnet/core/migration/100-to-110) documents the OpenAPI and security migrations.

## Automatic CSRF protection

ASP.NET Core 11 expands automatic CSRF protection for eligible endpoints.

Form-bound endpoints and Blazor Server-Side Rendering endpoints can receive protection automatically. JSON endpoints continue to require a protection review appropriate to their authentication model.

Applications with custom antiforgery configuration should test:

- form submissions;
- antiforgery token rendering;
- AJAX requests;
- Blazor SSR components;
- redirect and error flows;
- reverse-proxy header handling.

Do not disable automatic protection solely to make existing tests pass. Update the request and test environment to match the protected application.

## SignalR authentication refresh

SignalR can now refresh authentication without reconnecting.

This is useful for Blazor Server applications that need to react to an updated claims principal or token state. It also means an application may change authorization without replacing the entire connection.

Review:

- token lifetime;
- claims refresh frequency;
- authorization on hub methods;
- circuit state;
- disconnected and reconnected users.

Refreshing the claims does not remove the need to authorize each operation.

## Blazor improvements

Blazor 11 adds several useful features:

- virtualized lists gain `InitialItemIndex` and `ScrollToItemAsync`;
- rendered component subtrees can use `CacheView`;
- temporary/session data can persist across navigation;
- inactive server circuits can be paused with an opt-in package;
- static SSR gains client-side validation.

The virtualized API is useful for retaining a scroll position:

```razor
<Virtualize TItem="Product"
            Items="@Products"
            InitialItemIndex="500"
            @ref="_list" />
```

Blazor Server circuit pausing should be tested for large shared applications. The feature is opt-in and requires `Microsoft.AspNetCore.Components.Server.AutoPause`.

Blazor AI components remain preview or experimental. They should not be treated as stable framework contracts in a production application.

## System.Text.Json changes

.NET 11 expands `System.Text.Json` support for union types, streaming, polymorphism, and generic APIs.

Union values serialize as their active value instead of a wrapper:

```csharp
public union LookupResult(Product, NotFound);

JsonSerializer.Serialize<LookupResult>(result);
```

Ambiguous JSON cases require a documented classifier rather than relying on shape alone.

Async enumerable serialization can emit JSON Lines:

```csharp
await JsonSerializer.SerializeAsyncEnumerable(
    stream,
    events,
    topLevelValues: true);
```

The default remains a JSON array. JSON Lines use newline-delimited compact values and need a compatible reader or API contract.

F# discriminated unions also gain reflection support, but source generation, trimming, and Native AOT support remain limitations.

See the [.NET 11 library overview](https://learn.microsoft.com/dotnet/core/whats-new/dotnet-11/libraries) for the complete JSON and library change list.

## LINQ and library additions

.NET 11 adds `LeftJoin`, `RightJoin`, and `FullJoin` to LINQ:

```csharp
var items = customers.FullJoin(
    orders,
    customer => customer.Id,
    order => order.CustomerId,
    (customer, order) => new
    {
        customer,
        order
    });
```

Other new APIs include:

- Zstandard compression;
- additional memory stream adapters;
- process execution helpers;
- generic numeric generation;
- generic and open converter support;
- decimal and complex numeric types;
- reusable JSON writer state.

These APIs are convenient, but each needs a compatibility and package-policy check before replacing established application abstractions.

## Process execution

.NET 11 simplifies process execution and text capture:

```csharp
ProcessTextOutput result =
    await Process.RunAndCaptureTextAsync(
        "git",
        ["status", "--porcelain"]);

Console.WriteLine(result.StandardOutput);
Console.WriteLine(result.ExitStatus.ExitCode);
```

This API should not be used for shell interpretation or arbitrary user-supplied commands. Argument injection and platform differences still require explicit validation.

## Diagnostics and OpenTelemetry

Linux and macOS gain in-process crash-report logging. It can be enabled with:

```text
DOTNET_EnableCrashReport=1
DOTNET_EnableCrashReportOnly=1
```

ASP.NET Core also emits OpenTelemetry HTTP semantic-convention tags by default. Existing observability configuration should be checked for duplicate spans or attributes.

`MemoryCache` can expose OpenTelemetry metrics when statistics tracking is enabled. Enable the feature deliberately in applications that need cache observability.

These additions improve diagnosis, but crash reports and telemetry can contain sensitive process or request data. Review retention and redaction policies.

## Native AOT and containers

Native AOT remains a deliberate application deployment choice.

For an AOT application:

```xml
<PropertyGroup>
  <PublishAot>true</PublishAot>
  <UseOptimizedPublish>true</UseOptimizedPublish>
</PropertyGroup>
```

Validate trimming, reflection, serialization, dependency injection, source generation, and native platform dependencies.

The container publishing workflow gains multi-architecture support and reproducible image metadata.

`SOURCE_DATE_EPOCH` can make image metadata reproducible:

```bash
dotnet publish /t:PublishContainer \
  -p:ContainerRegistry=registry.example.com \
  -p:SOURCE_DATE_EPOCH="$(git log -1 --pretty=%ct)"
```

A reproducible digest is not the only container invariant. Still verify that:

- the base image is controlled;
- architecture-specific dependencies are available;
- secrets are not embedded;
- signing and provenance match the pipeline;
- health and startup behavior are correct.

## Cryptography

.NET 11 adds stable APIs for X25519 Diffie-Hellman and unpadded AES Key Wrap.

ML-KEM, HPKE, and caller-driven TLS session APIs remain experimental. They should be isolated behind explicit abstractions and should not be assumed interoperable until the hosting environment and algorithm support are verified.

TLS certificate behavior also changes. `SslStream` no longer downloads missing client-certificate intermediates by default. Applications that rely on AIA downloads need to provide the chain explicitly or deliberately configure certificate behavior.

Review certificate renewal and chain validation in the staging environment, not only in unit tests.

## Breaking changes worth checking

Before upgrading, review at least:

- OpenAPI 3.2 defaults;
- `Microsoft.OpenApi` 3.x APIs;
- ASP.NET Core automatic CSRF protection;
- SignalR and circuit behavior;
- TLS client-certificate intermediates;
- ZIP CRC validation;
- Unix mutex scope;
- C# 15 union type support;
- package and analyzer compatibility;
- test runner arguments;
- container publishing behavior.

Run the [.NET 11 compatibility list](https://learn.microsoft.com/dotnet/core/compatibility/11) and the [ASP.NET Core 11 breaking changes](https://learn.microsoft.com/aspnet/core/breaking-changes/11/overview) in addition to your normal test suite.

## A migration checklist

Use this before a production upgrade:

- Update `global.json` and project target frameworks.
- Update framework-aligned NuGet packages.
- Remove preview flags unless a preview feature is intentional.
- Build in Release mode.
- Run all unit and integration tests.
- Generate and validate OpenAPI documents.
- Review antiforgery behavior.
- Validate Blazor Server and WebAssembly startup.
- Test TLS certificate chains.
- Benchmark representative workloads.
- Test Native AOT or trimming separately.
- Verify container CPU and architecture support.
- Review telemetry and crash reporting.
- Deploy in a controlled rollout.

## Conclusion

.NET 11 is a broader platform upgrade than a collection of isolated APIs. It adds runtime performance, new SDK workflows, ASP.NET Core and Blazor capabilities, serialization improvements, container support, and cryptography APIs.

The practical value comes from identifying the few features that affect a specific application and testing the rest as compatibility boundaries.

Start with a normal .NET 11 retarget, run the application on real infrastructure, and upgrade preview capabilities separately. A migration should be proven through builds, integration tests, operational measurements, and a rollback plan—not by changing one target framework line and assuming success.
