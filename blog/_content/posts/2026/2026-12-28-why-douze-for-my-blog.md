---
title: "Why I Chose Douze to Build My Blog"
slug: why-douze-for-my-blog
author: agriffard
date: 2026-12-28T12:00:00Z
categories: [Development]
tags: [.NET, Douze, Blog, Static site]
description: "An introduction to Douze, the .NET static site generator, and why its simple workflow, fast builds, and Markdown support make it a great fit for my blog."
---

My blog is made mostly of articles, pages, and a few features that help readers find their way around. That is exactly the kind of site a static site generator is good at: it turns source content into ready-to-serve pages before they reach a visitor's browser.

I use [Douze](https://github.com/sebastienros/douze), a static site generator by Sébastien Ros. Its tagline is “Stupidly simple, blazing fast.” The appeal for me is not speed alone; it is having a small, understandable build process that fits the way I already work with .NET and Markdown.

## What is Douze?

Douze is a command-line tool that builds static websites from content, data, and templates. I write posts in Markdown, add metadata in YAML front matter, and use Liquid templates to shape the pages. Douze brings those pieces together and writes HTML files that can be hosted on a static host such as GitHub Pages.

The workflow is declared in [`blog/douze.yml`](https://github.com/agriffard/agriffard.github.io/blob/main/blog/douze.yml). It describes the steps this site needs: load data, read pages and their metadata, create permalinks and collections, paginate, render Liquid and Markdown, highlight code, apply layouts, write the output, and build the Pagefind search index.

That explicit pipeline is useful: I can see how a source file becomes a published page, and adapt the build without having to maintain a complete blogging platform of my own.

## Why use a static site generator for a blog?

An article is a document, not an interactive application. With a client-side app, the browser may need to download and start the application before it can render the article. With static generation, the article is already HTML when it is published. The browser can display the content directly, without running a .NET application to produce it.

Static output also keeps deployment straightforward. There is no application server to run or maintain: the host serves files. For this blog, GitHub Actions runs the build and publishes the generated site to GitHub Pages.

This approach does not mean giving up useful features. The site can still have navigation, archives, categories, an RSS feed, search, styling, and JavaScript where it adds value. The difference is that the articles themselves do not depend on a client-side rendering app.

## A workflow that fits .NET development

Douze is distributed as a .NET tool, so I can keep its version alongside the repository and use the same commands locally:

```sh
dotnet tool restore
dotnet tool run douze -- serve --source blog
dotnet tool run douze -- build --source blog --output publish
```

`serve` builds the site, hosts it locally, and reloads it when files change. Douze's cache lets it reuse work that is still up to date, so editing one article does not require needlessly repeating every build step.

The result is a short feedback loop: edit Markdown, preview the page, and publish the generated files through the existing CI workflow.

## The benefits I get from Douze

- **Content stays simple.** Articles are Markdown files with front matter, easy to edit and review.
- **The build stays visible.** A YAML workflow shows how content, layouts, and data become a site.
- **Local iteration is quick.** Live reload and caching make it easy to check changes as I write.
- **Hosting remains simple.** The output is static files that GitHub Pages can serve.
- **The site remains extensible.** Liquid templates, data files, CSS, JavaScript, and tools such as Pagefind let me keep the features I need.

Most importantly, I spend less effort maintaining custom rendering infrastructure and more time writing and improving the content.

## A focused tool for a focused job

Douze is not a reason to turn every website into a static site. Applications with frequently changing, personalized data or substantial server-side behavior may need a different architecture.

But for a blog whose content is published as articles and pages, a static generator is a natural fit. Douze gives me a .NET-friendly way to build that site, keep the process understandable, and publish ordinary HTML. That makes it a practical tool for generating my blog—not just an interesting fast build tool.

If you maintain a content-focused site and work in the .NET ecosystem, take a look at [Douze](https://github.com/sebastienros/douze).
