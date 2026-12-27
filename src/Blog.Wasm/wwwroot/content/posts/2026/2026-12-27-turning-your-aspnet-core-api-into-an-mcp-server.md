---
title: "Turning Your ASP.NET Core API into an MCP Server"
slug: turning-your-aspnet-core-api-into-an-mcp-server
author: agriffard
pubDatetime: 2026-12-27T12:00:00Z
categories: [Development]
tags: [MCP, ASP.NET Core, CSharp, AI, Security]
description: "Learn what to expose when turning an ASP.NET Core API into an MCP server, which operations to keep private, and how to protect tools with authentication and authorization."
---

An ASP.NET Core API already contains useful capabilities: data queries, domain operations, integrations, and workflows. Model Context Protocol, or MCP, gives an AI client a structured way to discover and call those capabilities.

The result is not a new API gateway. It is a deliberately smaller interface for agents. A controller that works for a human application is not automatically safe or useful as an MCP tool.

This article shows how to add MCP to an ASP.NET Core application, choose an MCP surface, keep sensitive operations behind the application boundary, and authenticate requests.

## Expose capabilities, not controllers

Start by defining MCP tools around meaningful user or system goals.

Good tool names describe an operation:

- `search_orders`
- `get_order_status`
- `create_support_case`
- `calculate_shipping_date`

Avoid exposing:

- raw CRUD operations for every entity;
- internal database identifiers;
- implementation-specific HTTP routes;
- a generic SQL or shell execution tool;
- an "invoke endpoint" tool that accepts arbitrary URLs.

A tool should have a clear contract, a focused purpose, and predictable authorization rules. MCP clients can inspect the JSON schema generated from method parameters, so parameter descriptions matter.

You can register tools with the official C# SDK. Start by installing the ASP.NET Core package:

```bash
dotnet add package ModelContextProtocol.AspNetCore
```

Register the MCP server and expose one tool class:

```csharp
using System.ComponentModel;
using Microsoft.AspNetCore.Authorization;
using ModelContextProtocol.AspNetCore;
using ModelContextProtocol.Server;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddAuthorization();
builder.Services.AddHttpContextAccessor();

builder.Services.AddMcpServer()
    .WithHttpTransport(options =>
    {
        options.SessionMode = HttpServerSessionMode.Stateless;
    })
    .AddAuthorizationFilters()
    .WithToolsFromAssembly();

var app = builder.Build();

app.UseAuthentication();
app.UseAuthorization();

app.MapMcp("/mcp").RequireAuthorization();

app.Run();
```

Stateless HTTP is a good default for a server that does not need sampling, elicitation, roots, or other server-to-client requests. It is also easier to scale because each request is independent.

The SDK maps a Streamable HTTP endpoint at the configured route. The endpoint supports MCP protocol requests such as tool discovery and tool execution.

## Keep tools small and descriptive

An MCP tool class can wrap application services instead of bypassing them:

```csharp
[McpServerToolType]
public sealed class OrderTools
{
    private readonly IOrderService _orderService;

    public OrderTools(IOrderService orderService)
    {
        _orderService = orderService;
    }

    [Authorize(Policy = "McpOrdersRead")]
    [McpServerTool, Description(
        "Searches orders visible to the current caller.")]
    public async Task<IReadOnlyList<OrderSummary>> SearchOrders(
        [Description("Customer reference, partial values are supported")]
        string query,
        [Description("Maximum number of results to return")]
        int maxResults = 20,
        CancellationToken cancellationToken = default)
    {
        maxResults = Math.Clamp(maxResults, 1, 100);

        return await _orderService.SearchAsync(
            query,
            maxResults,
            cancellationToken);
    }
}
```

Keep the same authorization and business validation in the tool as you would in a normal API or domain service. An MCP tool is another entry point, not a privileged escape hatch.

Description quality is part of the interface:

- describe what the tool does;
- describe limits and units;
- mark required and optional parameters;
- document what data the caller receives;
- return structured, stable result types.

Use an enum or a small union of allowed values when an argument has a closed set of choices. It gives the model and the application a clearer contract.

## What to keep out

### Do not map every controller automatically

MCP discovery is not REST reflection. An AI client should not see your entities, route hierarchy, database conventions, or internal exceptions.

Create a separate application layer for agent-facing operations when the REST surface is not a good fit.

### Do not expose secrets or private context

Avoid tools that reveal:

- API keys or connection strings;
- signing keys or secrets;
- authentication cookies;
- internal infrastructure details;
- full customer records when only a summary is needed;
- unrestricted file paths or document content.

Never include a secret in a tool description or generated schema. The model should receive only the minimum context required for the operation.

### Do not expose dangerous administration

Treat commands such as these as privileged operations:

- changing roles or permissions;
- deleting users or production data;
- deploying an application;
- restarting infrastructure;
- changing firewall or network configuration;
- executing arbitrary code or shell commands.

If a workflow needs human approval, expose a read-only preview or draft tool first. Keep execution behind an approval step and re-check authorization immediately before the side effect.

### Do not return raw exceptions

An exception message can expose SQL details, stack data, tenant information, or internal service names.

Log the complete exception on the server and return a stable error message or a structured tool error. Let the caller retry, narrow a query, or ask for human help according to the failure.

### Do not assume the model will validate input

The model generates arguments. It does not replace server-side validation.

Validate:

- identifier formats;
- string lengths;
- ranges and limits;
- allowed enums;
- tenant ownership;
- authorization for the requested resource;
- record state before updates;
- idempotency keys for operations that can retry.

Tool calls can be repeated by agents, automation, or network layers. Use idempotency for consequential actions and make state transitions explicit.

## Design the authentication boundary

An MCP server is a network endpoint. It must authenticate and authorize independently of the UI or the model host.

For remote MCP servers, the usual pattern is:

1. The client obtains an OAuth or OpenID Connect access token.
2. The MCP request sends the token as a bearer credential.
3. ASP.NET Core validates the issuer, audience, lifetime, and signature.
4. Authorization policies verify scopes or application roles.
5. The tool re-checks tenant and resource ownership.

Configure JWT bearer authentication and an authorization policy:

```csharp
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;
using ModelContextProtocol.AspNetCore.Authentication;

builder.Services.AddAuthentication(options =>
{
    options.DefaultChallengeScheme =
        McpAuthenticationDefaults.AuthenticationScheme;
    options.DefaultAuthenticateScheme =
        JwtBearerDefaults.AuthenticationScheme;
})
.AddJwtBearer(options =>
{
    options.Authority = builder.Configuration["Auth:Authority"];
    options.TokenValidationParameters = new TokenValidationParameters
    {
        ValidateIssuer = true,
        ValidIssuer = builder.Configuration["Auth:Issuer"],
        ValidateAudience = true,
        ValidAudience = builder.Configuration["Auth:Audience"],
        ValidateLifetime = true,
        ValidateIssuerSigningKey = true
    };
});

builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("McpOrdersRead", policy =>
    {
        policy.RequireAuthenticatedUser();
        policy.RequireClaim("scp", "mcp:orders.read");
    });
});
```

The exact claim depends on your identity provider. OAuth access tokens commonly use `scp` or `scope`, while Microsoft identity platforms and application APIs may use different claim mappings. Configure the provider consistently and test it with an actual token.

MCP's protected resource metadata also helps OAuth clients discover the authorization server. The C# SDK exposes `AddMcp` for resource metadata and protected-resource configuration:

```csharp
builder.Services
    .AddAuthentication(options =>
    {
        options.DefaultChallengeScheme =
            McpAuthenticationDefaults.AuthenticationScheme;
        options.DefaultAuthenticateScheme =
            JwtBearerDefaults.AuthenticationScheme;
    })
    .AddJwtBearer()
    .AddMcp(options =>
    {
        options.ResourceMetadata = new()
        {
            ResourceDocumentation =
                "https://api.example.com/docs/mcp",
            AuthorizationServers =
            {
                "https://identity.example.com"
            },
            ScopesSupported =
            [
                "mcp:orders.read",
                "mcp:support.create"
            ]
        };
    });
```

Use HTTPS in every environment where credentials or MCP messages cross a network. Keep authority and audience values in configuration, and avoid accepting a token intended for a different API.

## Separate authentication from tool-level authorization

Endpoint authorization answers: "Is this caller allowed to use the MCP server?"

Tool authorization answers: "Is this caller allowed to perform this operation?"

Use both.

```csharp
[McpServerToolType]
public sealed class SupportTools
{
    [Authorize(Policy = "McpSupportCreate")]
    [McpServerTool, Description(
        "Creates a support case with a customer-visible summary.")]
    public async Task<CreateSupportCaseResult> CreateSupportCase(
        [Description("The short case title")] string title,
        [Description("The customer-visible problem summary")] string summary,
        CancellationToken cancellationToken)
    {
        // Validate ownership and create the case through the application service.
        return await Task.FromResult(
            new CreateSupportCaseResult("case-placeholder"));
    }
}

public sealed record CreateSupportCaseResult(string CaseId);
```

`[Authorize]` on a tool requires `AddAuthorizationFilters()` on the MCP server. `RequireAuthorization()` on `MapMcp()` provides endpoint-level protection. The SDK also supports `[AllowAnonymous]` where an anonymous tool is intentionally needed.

Do not use tool authorization only as a display hint. The application service must enforce the same tenant, owner, and role rules.

## Handle browser CORS carefully

MCP clients are not necessarily browsers. If browser access is required, configure CORS narrowly.

Allow only the required origins, methods, headers, and exposed response headers. Do not combine `AllowAnyOrigin` with credentialed requests, and do not expose the MCP endpoint to every origin merely to make a local prototype work.

For a browser client, the usual required request headers include `Content-Type`, `Authorization`, and `MCP-Protocol-Version`. `WWW-Authenticate` may need to be exposed if the client handles authentication challenges.

## Log and test the full trust path

An MCP server needs the same operational controls as every public API:

- structured logs for tool starts and failures;
- correlation identifiers;
- metrics for tool latency and error rate;
- authentication failure monitoring;
- request size limits;
- rate limits;
- timeouts;
- sensitive-data redaction;
- audit records for consequential operations.

Do not log complete bearer tokens or unredacted model arguments. Log the tool name, authenticated principal or subject, tenant, resource identifiers, outcome, and duration.

Test:

- missing and invalid tokens;
- wrong audience;
- expired tokens;
- insufficient scopes;
- cross-tenant resource access;
- invalid and excessive parameters;
- repeated calls and retries;
- tool failures;
- authorization changes during execution;
- anonymous and browser cross-origin behavior.

## A practical exposure checklist

Before publishing an MCP server, ask:

- Does every tool represent a useful business capability?
- Can it be misunderstood or invoked with ambiguous parameters?
- Does it expose only the minimum required data?
- Does it require the correct scope or role?
- Does the domain service enforce tenant ownership?
- Can it perform an irreversible side effect?
- Does it support human approval when needed?
- Is repeated execution safe?
- Are errors safe to return?
- Can the endpoint be rate limited and audited?
- Is authorization tested independently of the MCP client?

## Conclusion

Turning an ASP.NET Core API into an MCP server should add a curated capability surface, not expose the REST implementation.

Start with a few high-value tools. Use clear descriptions and structured results. Keep credentials, administration, unrestricted execution, and raw implementation details out. Protect the HTTP endpoint with authentication, enforce scopes and policies at the tool boundary, and repeat ownership and tenant checks in the application service.

MCP makes software easier for AI agents to use. The server still needs to remain easy for your security model to control.

## Further reading

- [Model Context Protocol C# SDK](https://github.com/modelcontextprotocol/csharp-sdk)
- [Building an MCP server](https://github.com/modelcontextprotocol/csharp-sdk/blob/main/docs/concepts/getting-started.md)
- [Authentication and authorization](https://github.com/modelcontextprotocol/csharp-sdk/blob/main/docs/concepts/filters.md)
