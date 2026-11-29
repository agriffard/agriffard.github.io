---
title: "Measuring the Quality of AI-Generated Code"
slug: measuring-the-quality-of-ai-generated-code
author: agriffard
pubDatetime: 2026-10-10T12:00:00Z
categories: [Development]
tags: [AI, CodeQuality, Testing, SoftwareEngineering]
description: "A practical framework for measuring AI-generated code with build checks, tests, static analysis, security review, maintainability signals, and delivery metrics."
draft: true
---

AI-generated code can compile, pass tests, and still be a poor contribution. It can also implement a feature correctly while introducing an abstraction that is costly to maintain.

The problem is not only whether the code is correct. It is whether it is correct in the intended environment, secure against realistic misuse, understandable to the team, and economical to operate and change.

Measuring AI-generated code therefore requires a system of evidence, not a single score.

## Do not optimize for lines or acceptance

Counting generated lines is almost useless. A shorter implementation is not automatically better, and a longer implementation may be justified by validation, observability, or maintainability.

Likewise, measuring the percentage of suggestions accepted by a developer says little about quality. An accepted patch may:

- solve a trivial task;
- introduce a subtle bug;
- duplicate existing behavior;
- create a dependency;
- expose a security flaw;
- save ten minutes of typing and create hours of maintenance.

Code quality needs outcomes that correspond to engineering risk.

## Build a quality scorecard

A practical scorecard has several independent categories:

| Category | Primary evidence |
|---|---|
| Correctness | Tests, integration tests, property tests |
| Build health | Compilation, warnings, analyzers |
| Security | Secret detection, dependency checks, threat-based review |
| Reliability | Error handling, timeouts, retries, observability |
| Maintainability | Diff size, complexity, naming, duplication |
| Performance | Benchmarks, allocations, latency |
| Delivery | Review time, cycle time, rework |
| Operability | Logs, metrics, traces, rollback |

No category should compensate for a critical failure in another. An implementation with excellent benchmarks but no authentication is not acceptable, regardless of its benchmark score.

## Start with correctness

Correctness is still the first measurable quality.

At minimum, run:

- unit tests;
- integration tests;
- API contract tests;
- database tests;
- deterministic end-to-end tests;
- targeted security tests.

Where behavior is difficult to express as examples, property-based testing can add coverage:

```csharp
public static bool NormalizePreservesInvariants(
    IReadOnlyList<string> values)
{
    var normalized = Normalizer.Normalize(values);

    return normalized.Distinct(StringComparer.OrdinalIgnoreCase)
        .Count() == normalized.Count;
}
```

This example should not be treated as a complete test. It is a reminder that some quality properties are easier to express as invariants than as isolated examples.

### Mutation testing

Tests that pass can still be weak.

Mutation testing changes small parts of the implementation and verifies whether the tests detect the change. A useful mutation may change a comparison, remove a guard, or replace a value.

If a mutant survives, the test suite cannot distinguish the incorrect behavior from the original implementation.

For AI-generated code, mutation testing is valuable when the implementation appears overly generic and the tests mainly confirm the happy path.

## Verify reproducible builds

A generated change should compile in the same environment used by the project.

Measure:

- clean build success;
- warning count;
- analyzer failure count;
- target framework compatibility;
- platform-specific behavior;
- formatting compliance;
- dependency drift.

Treat warnings as policy-sensitive. A warning introduced by generated code is not necessarily a build failure, but silently increasing the warning count creates technical debt.

```bash
dotnet build --configuration Release --warnaserror
dotnet test --configuration Release
dotnet format --verify-no-changes
```

These commands establish a baseline, but the CI configuration should use the repository's supported framework and test strategy.

## Measure test quality, not only test count

The number of tests generated for a feature says very little.

Ask:

- Do the tests verify behavior or implementation details?
- Can a test catch the realistic bug?
- Does the test use production-like dependencies?
- Is the setup longer than the behavior being tested?
- Does the test depend on wall-clock time or machine state?
- Does it still pass after removing the implementation under test?

For example, a test that asserts private field values is generally less useful than a test that verifies a returned state or observable side effect.

```csharp
[Fact]
public async Task CreateOrder_WhenInventoryIsAvailable_ReturnsCreatedOrder()
{
    var handler = new CreateOrderHandler(
        new FakeInventoryStore(available: true),
        new FakeOrderStore());

    var result = await handler.HandleAsync(
        new CreateOrderCommand("SKU-42", Quantity: 1),
        CancellationToken.None);

    Assert.True(result.IsSuccess);
    Assert.NotEqual(Guid.Empty, result.Value.OrderId);
}
```

The test should cover the outcome and important state, not merely prove that mocked methods were called.

## Review the diff as a change

AI tools can produce a large diff for a small feature. Diff quality matters.

Track:

- files changed;
- lines added and removed;
- unrelated modifications;
- dependencies added;
- public API changes;
- configuration changes;
- generated or vendored files.

A 300-line solution for a 20-line feature is not automatically wrong, but it deserves a reason.

The review should ask:

- Does the implementation match the repository's conventions?
- Did the tool change an unrelated file?
- Is a framework abstraction needed or invented?
- Does it reuse existing services?
- Is a new library justified?
- Would a team member accept this patch independently?

The final question is important: do not judge the code because it was generated. Judge whether a human author would pass the same review.

## Measure complexity carefully

Cyclomatic complexity, coupling, and cognitive complexity can reveal hot spots, but they are indicators rather than verdicts.

Useful comparisons include:

- complexity before and after;
- complexity against similar features;
- complexity in high-risk modules;
- the number of dependencies in a public type;
- the depth of method calls;
- the duplication of a domain rule.

Do not set a low complexity threshold and automatically fail every useful implementation. A state machine, parser, or retry policy may legitimately have more branches than a simple service.

Instead, investigate the outlier:

```text
Before: 4
After: 18
Reason: state validation, parsing, retries, fallback logic
Action: extract named operations or model a state transition
```

A high score should trigger review, not mechanically penalize correct behavior.

## Check security as a separate dimension

Generated code is not secure simply because it uses parameters, HTTPS, or an identity library.

Review:

- authentication and authorization boundaries;
- tenant isolation;
- SQL and command injection;
- deserialization;
- path traversal;
- SSRF;
- secrets;
- logging of sensitive data;
- dependency vulnerabilities;
- unsafe reflection;
- insecure random values;
- resource exhaustion;
- file and upload handling.

```csharp
// Review with the route, principal, and tenant context.
app.MapDelete("/customers/{customerId:guid}", async (
    Guid customerId,
    ClaimsPrincipal user,
    DeleteCustomerHandler handler,
    CancellationToken cancellationToken) =>
{
    if (!user.HasClaim("permission", "customers.delete"))
    {
        return Results.Forbid();
    }

    await handler.HandleAsync(customerId, cancellationToken);
    return Results.NoContent();
});
```

The framework call is not enough. The test suite should verify who can delete a customer, whether one tenant can target another tenant, and whether a failure is audited.

## Measure maintainability through rework

Static metrics alone do not reveal whether the team can maintain a change.

Track rework after merging:

- follow-up fixes;
- reverted commits;
- reopened bugs;
- hotfixes;
- review comments reopened after implementation;
- time spent understanding the change;
- defects found in similar generated features.

For agentic workflows, compare rework by task type:

| Task | Defect escape rate | Review time | Rework |
|---|---:|---:|---:|
| Test-only change | Low | Low | Low |
| CRUD endpoint | Medium | Medium | Medium |
| Domain behavior | Medium | High | Medium |
| Concurrency change | High | High | High |
| Security change | High | High | High |

These values should come from your telemetry and defect database, not from a generic benchmark.

High rework is a signal to constrain the agent or require stronger review. It is not automatically a reason to prohibit AI usage for the task.

## Add runtime and operational measurements

Correct code can still be difficult to operate.

Measure:

- latency and tail latency;
- memory usage;
- allocations;
- database round trips;
- lock contention;
- queue depth;
- retry volume;
- cancellation behavior;
- failure rate;
- recovery time.

For example, an agent may implement pagination but perform an extra database query for every page item. Unit tests pass, but the implementation does not scale.

Benchmarks should compare the implementation against a baseline or a defined performance budget:

```text
Baseline: 25 ms p95
Budget: 40 ms p95
Measured: 31 ms p95
Result: Pass
```

An implementation that improves average latency but worsens p95 or memory use is not clearly better.

## Evaluate observability

Generated code should answer operational questions:

- Which operation failed?
- Which tenant or request was affected?
- What was the external dependency?
- How long did it take?
- Was the operation retried?
- How was the request correlated?

Tests can verify that an exception handler writes the required log fields or emits a metric. This is easier than expecting an engineer to notice missing telemetry during a production incident.

Avoid high-cardinality labels and logging secrets. The quality goal is useful diagnostics, not the largest possible telemetry volume.

## A practical evaluation pipeline

For pull requests that may contain AI-generated code, a pipeline can enforce a baseline:

1. **Build and format**
2. **Run unit and integration tests**
3. **Run analyzers**
4. **Check dependencies and secrets**
5. **Compare complexity and diff size**
6. **Run relevant benchmarks**
7. **Require human review**
8. **Deploy behind a controlled rollout**
9. **Measure errors and rework**

The strongest signals should stop the pipeline when necessary. Static metrics can inform review, but critical build, test, security, and policy failures should remain blocking.

## Code review prompts

The reviewer can ask the tool or the author to answer the following:

- What behavior is untested?
- Which external dependency can fail?
- What assumptions are hidden in the implementation?
- Where can a user exceed normal limits?
- Which new abstraction is required and which is speculative?
- What happens after cancellation or timeout?
- How is the data isolated by tenant or principal?
- How can this change be reversed?

The answers should be used to improve the implementation and the review, not as a substitute for verifying it.

## Human measurement matters too

Several useful human metrics are easy to collect:

- developer confidence;
- reviewer confidence;
- time to understand the change;
- time to implement and repair;
- percentage of review comments requiring a code change;
- number of follow-up commits;
- whether the generated solution matched existing conventions.

Use surveys cautiously. Ask about the code contribution immediately after the review, not weeks later, and keep the responses separate from performance evaluations.

The purpose is to improve the workflow. A developer should not be penalized for rejecting unsafe or poorly designed generated code.

## Avoiding benchmark theater

A benchmark can look scientific while measuring the wrong thing.

Poor benchmarks include:

- comparing speed only by characters accepted;
- counting test cases without checking test validity;
- assigning an arbitrary "AI quality" number;
- rewarding test generation instead of bug detection;
- comparing tools on toy tasks unrelated to the repository;
- using pass/fail results that ignore cost and rework.

A good benchmark should:

- use representative tasks;
- include hidden edge cases;
- run repeatedly;
- preserve repository context;
- measure the total workflow;
- compare against a human-authored baseline;
- verify the result independently.

## A balanced quality model

Code quality in this context can be summarized as:

```text
Quality =
    Correctness
  + Security
  + Reliability
  + Maintainability
  + Operability
  - Avoidable complexity
  - Rework
  - Delivery risk
```

It is not a formula for every organization, and the values must come from the system. It is a reminder that "the code ran" is not enough.

## Conclusion

AI-generated code should be measured the same way serious teams measure any code: with reproducible builds, relevant tests, static and security analysis, runtime evidence, review quality, and operational outcomes.

The most effective organization is not the one that declares every generated contribution acceptable or rejects all of it. It is the one that knows where AI performs well, where human judgment is essential, and which evidence is required before a change reaches production.
