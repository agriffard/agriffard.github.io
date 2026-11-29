---
title: "Orchard Core and Blazor: Combining CMS and Modern UI"
slug: orchard-core-and-blazor-combining-cms-and-modern-ui
author: agriffard
pubDatetime: 2026-10-05T12:00:00Z
categories: [OrchardCore]
tags: [OrchardCore, Blazor, DotNet, CMS]
description: "Combine Orchard Core's CMS, content model, and modular rendering with Blazor components, choosing between server-side, WebAssembly, and API-hosted integration."
draft: true
---

Orchard Core and Blazor solve different problems.

Orchard Core provides a modular CMS: content types, parts and fields, workflows, tenants, themes, authorization, recipes, and a configurable rendering pipeline. Blazor provides a component model for building interactive C# user interfaces.

Combining them works best when the CMS owns content and editorial workflow, and Blazor owns the interactive experience. It does not require replacing the Orchard Core rendering system or embedding an entire application in one page.

## Choose an integration boundary

The most important decision is where Blazor executes.

| Approach | Best fit | Tradeoff |
|---|---|---|
| Blazor Server component inside Orchard | Rich forms and dashboards with server access | Requires a persistent SignalR connection |
| Blazor WebAssembly component inside Orchard | Interactive client-side widgets | More startup cost and a separate API boundary |
| Blazor application hosted separately | A complete application with its own navigation | CMS content must be requested and controlled explicitly |
| Razor UI calling Blazor for isolated features | Incremental adoption | Extra hosting and component complexity |

Orchard Core remains a useful host for server-rendered pages and Blazor Server components. A Blazor WebAssembly app can also consume Orchard content through APIs, GraphQL, or a deliberately exposed read model.

## Use server-rendered content for the CMS

Start with Orchard Core for pages that primarily contain managed content.

An article can use Orchard Core content parts and fields, remain visible to themes and search engines, and render through the normal Shape pipeline:

```text
Orchard Core page
├── Layout
├── Content item
├── Article title
├── Article body
├── Author
└── Blazor ordering widget
```

This gives editors control over the article and allows developers to add a focused interactive component.

```razor
@page "/shop"

<h1>Shop</h1>

<ProductSearch />
```

The page should not wait for a WebAssembly runtime merely to render static article text. Blazor should enhance the page where interaction adds value.

## Blazor Server components

Blazor Server is often the simplest integration inside an Orchard Core application.

It executes C# on the server and streams UI updates over a SignalR connection. It can use server-side services and existing application dependencies more directly.

For example, an interactive filter may look like this:

```razor
@using System.ComponentModel

<div class="product-filter">
    <label>
        Search
        <input @bind="SearchText"
               @bind:event="oninput"
               class="form-control" />
    </label>

    <button class="btn btn-primary"
            @onclick="SearchAsync"
            disabled="@IsSearching">
        Search
    </button>
</div>

@if (Products is not null)
{
    <ul>
        @foreach (var product in Products)
        {
            <li>@product.Name</li>
        }
    </ul>
}

@code {
    [Parameter]
    public string Category { get; set; } = "";

    [Inject]
    public required IProductQuery ProductQuery { get; set; }

    private string SearchText { get; set; } = "";
    private bool IsSearching { get; set; }
    private IReadOnlyList<ProductSummary>? Products { get; set; }

    private async Task SearchAsync()
    {
        IsSearching = true;

        try
        {
            Products = await ProductQuery.SearchAsync(
                Category,
                SearchText);
        }
        finally
        {
            IsSearching = false;
        }
    }
}
```

The query can be a separate Orchard module, a service backed by content items, or an external catalog API.

Blazor Server should be used cautiously for high-concurrency, latency-sensitive, or long-lived disconnected experiences. Each connected circuit has server state and scaling implications.

## Blazor WebAssembly components

Blazor WebAssembly can run an interactive experience entirely in the browser after the application assemblies are downloaded.

This model is useful for:

- calculators;
- configurators;
- offline-capable tools;
- rich client dashboards;
- interactions that do not need server round trips for every UI event;
- applications where the browser owns some or all state.

The WebAssembly component can receive initial data from a host page:

```razor
@inject HttpClient Http

<h2>@Product.Name</h2>

<button @onclick="AddToBasket">Add to basket</button>

@code {
    [Parameter]
    public required ProductDto Product { get; set; }

    private async Task AddToBasket()
    {
        await Http.PostAsJsonAsync(
            "/api/basket/items",
            new BasketItem(Product.Id, 1));
    }
}
```

The public API should remain explicit. Do not assume that browser-side code can bypass Orchard Core authorization or inspect server-only services.

The initial download should also be justified. A small search form is often faster and simpler as plain JavaScript or a server-rendered interactive component.

## Host a separate Blazor application

A larger application can be separate from the Orchard Core CMS:

```text
Browser
  ├── Orchard Core public or editorial site
  └── Blazor application
       └── Orchard Core API or dedicated application service
```

This boundary is useful when the application has:

- its own routing;
- independent deployment needs;
- a different authentication model;
- a large client runtime;
- complex state and local workflow;
- a product surface distinct from the content website.

Keep the public CMS and application contracts separate. The CMS should expose a versioned API or read model, not require the client to understand internal Shape types or content item storage.

A DTO for a product can therefore omit CMS implementation details:

```csharp
public sealed record ProductDto(
    Guid Id,
    string Name,
    string Slug,
    decimal Price);
```

The mapping belongs in an Orchard module or application service.

## Combining Orchard Core content and Blazor state

The CMS should define editorial content, and Blazor should consume a stable representation of it.

For example:

```csharp
public sealed record ArticleCard(
    Guid Id,
    string Title,
    string Summary,
    string Url,
    string? ImageUrl);
```

A Blazor article list can request this DTO while Orchard editors continue to manage the underlying content items.

This separation avoids coupling the component to Orchard Core's dynamic content APIs:

```csharp
@inject IArticleApi ArticleApi

@foreach (var article in Articles)
{
    <article>
        <a href="@article.Url">@article.Title</a>
        <p>@article.Summary</p>
    </article>
}

@code {
    private IReadOnlyList<ArticleCard> Articles { get; set; } =
        Array.Empty<ArticleCard>();

    protected override async Task OnInitializedAsync()
    {
        Articles = await ArticleApi.GetLatestAsync();
    }
}
```

The CMS remains the source of editorial truth. The API or mapping layer remains the source of the UI contract.

## Authentication

Do not confuse authentication in Orchard Core with authentication in a separate Blazor application.

For server-side components, Orchard Core authentication middleware and authorization services may be available directly.

For WebAssembly, consider:

- cookies from the Orchard Core host;
- OpenID Connect;
- Entra ID;
- a dedicated identity provider;
- a reverse proxy identity boundary.

A browser does not receive stronger authorization because it is running Blazor. Every API operation must verify the principal and tenant.

For Orchard tenants, also verify that the selected tenant is the expected tenant. A valid global identity does not automatically grant access to a tenant's content or operations.

## Content editing and preview

CMS integration should preserve editorial preview.

An editor should be able to:

- preview draft content;
- navigate to a real preview URL;
- see published and draft versions clearly;
- render Blazor components with a representative state;
- avoid running side effects during preview;
- see validation and configuration errors.

Do not execute payments, emails, exports, or external mutations merely while rendering a preview.

If a component depends on a live catalog or basket, provide a preview implementation or clearly labeled sample data.

## Use Orchard tenants intentionally

Tenancy is useful when separate sites need independent content, themes, configuration, or modules.

Before combining Blazor and Orchard tenants, decide:

- whether every tenant receives the same component assemblies;
- whether tenant-specific components are allowed;
- whether API routes include the tenant context;
- which configuration and secrets are tenant-specific;
- whether one identity can access several tenants;
- whether URL isolation is sufficient or data isolation is also required.

Tenant-aware components should obtain configuration and services through Orchard's tenant scope.

## Modules and project structure

A modular structure can isolate integration code:

```text
src/
  Orchard.AppHost/
  Orchard.ProductModule/
    Controllers/
    Models/
    Services/
    Views/
  Orchard.BlazorComponents/
  Orchard.PublicApi/
  Orchard.Tests/
```

The exact structure depends on the deployment. A Blazor Server component may reside in the Orchard host or module. A WebAssembly application may be a separate project with a separate build and deployment pipeline.

Keep CMS infrastructure out of reusable UI components when possible. For example, the component can depend on `IProductQuery`, while the Orchard module implements the query and maps content items.

## API design

If Blazor communicates with Orchard Core, expose operations rather than storage details.

Prefer:

```csharp
app.MapGet("/api/articles/{slug}", GetArticleAsync);
app.MapPost("/api/basket/items", AddBasketItemAsync);
```

to requiring the client to:

- understand content item JSON;
- know Orchard field names;
- build CMS URLs;
- perform tenant-specific routing.

The API can use Orchard content services internally and return stable application DTOs.

## SEO and progressive enhancement

Most public CMS pages benefit from server-rendered HTML.

Use Blazor for:

- filters;
- calculators;
- editors;
- dashboards;
- forms;
- personalized areas.

Keep the main article, product description, navigation, and canonical metadata available in server-rendered output. Search engines and social crawlers should not need to execute a large WebAssembly application to discover the page.

Prerender interactive components where supported and useful. Verify the loading behavior and avoid duplicating UI when the component initializes.

## A hybrid example

A product page can combine both systems:

```text
Orchard Core
├── Product content item
├── Description and specifications
├── CMS-managed SEO metadata
└── Blazor configurator
    ├── Selection state
    ├── Price calculation
    ├── Stock check
    └── Add-to-basket action
```

The product description and SEO content remain Orchard content. The configurator remains a Blazor component. The API resolves stock and basket operations in server-side services.

This combines editorial control with application interactivity without turning every CMS page into a full client application.

## When not to combine them

A separate Blazor application may be unnecessary when:

- the content is small;
- most pages are static;
- the CMS must control nearly every page;
- users do not need real-time interaction;
- JavaScript or a form is sufficient;
- the team cannot operate an additional application pipeline.

A CMS also should not become a general distributed application bus. Complex workflows, domain services, and external integrations can have boundaries outside Orchard.

## Conclusion

Orchard Core and Blazor complement one another when they own different responsibilities.

Orchard Core can manage content, tenants, themes, authorization, workflows, and the page model. Blazor can provide the interactive UI for selected areas or as a separate application.

The integration should remain explicit:

- server-render public and editorial content;
- expose stable application APIs;
- keep authorization on the server;
- isolate CMS-specific types from client contracts;
- use WebAssembly only where client-side interactivity justifies the cost;
- test preview, tenant isolation, and API behavior.

The result is a CMS that remains editable and discoverable while selected experiences become genuinely modern and interactive.
