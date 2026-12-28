# Antoine Griffard

This site is built with [Bouze](https://github.com/sebastienros/bouze) and published to GitHub Pages.

## Local development

Install Bouze v0.2.0 with the official installer:

```powershell
& ([scriptblock]::Create((irm https://github.com/sebastienros/bouze/releases/download/v0.2.0/install.ps1))) -Version 0.2.0
```

On Linux or macOS:

```sh
curl -fsSL https://github.com/sebastienros/bouze/releases/download/v0.2.0/install.sh | sh -s -- --version 0.2.0
```

Start the local site:

```sh
bouze serve --source blog
```

Build the static site into `publish`:

```sh
bouze --source blog --output publish
```

Articles and pages are Markdown or Liquid templates in `blog/_content`. Shared layouts and includes are in `blog/_includes`, and site settings and project/skill data are in `blog/_data`. The GitHub Actions workflow builds the site and deploys it to the `gh-pages` branch.
