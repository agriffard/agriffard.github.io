# Antoine Griffard

This site is built with [Douze](https://github.com/sebastienros/douze) and published to GitHub Pages.

## Local development

Restore the repository's pinned [Douze from NuGet Gallery](https://www.nuget.org/packages/douze):

```sh
dotnet tool restore
```

Start the local site with live reload:

```sh
dotnet tool run douze -- serve --source blog
```

Build the static site into `publish`:

```sh
dotnet tool run douze -- build --source blog --output publish
```

Articles and pages are Markdown or Liquid templates in `blog/_content`. Shared layouts and includes are in `blog/_includes`, and site settings and project/skill data are in `blog/_data`. The GitHub Actions workflow builds the site and deploys it to the `gh-pages` branch.
