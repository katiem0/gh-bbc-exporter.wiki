# gh-bbc-exporter

A GitHub `gh` [CLI](https://cli.github.com/) extension for exporting Bitbucket Cloud
repositories into a format compatible with GitHub Enterprise migrations.

## Overview

This extension helps you migrate repositories from Bitbucket Cloud to GitHub Enterprise Cloud,
GitHub Enterprise Cloud Managed Users, and GitHub Enterprise Cloud with data residency
by creating an export archive that matches the format expected by GitHub Enterprise Importer (GEI).

The exporter creates a complete migration archive containing:

- Repository metadata
- Git objects (commits, branches, tags)
- Pull requests with comments
- Pull request reviews
- User information

## Installation

```sh
gh extension install katiem0/gh-bbc-exporter
```

For more information: [`gh extension install`](https://cli.github.com/manual/gh_extension_install).

## Prerequisites

- [GitHub CLI](https://cli.github.com/) installed and authenticated
- Bitbucket Cloud workspace administration access
- Go 1.19 or higher (if building from source)

## Quick Navigation

- [[Authentication]] — Bitbucket authentication options and methods
- [[Export Command]] — Exporting repositories from Bitbucket Cloud
- [[Migrate Command]] — Combined export and import to GitHub
- [[Advanced Options]] — Skip commit lookups and filtering
- [[Import with GEI]] — Importing archives using GitHub Enterprise Importer
- [[Export Format]] — Archive structure reference
- [[Limitations]] — Known limitations
- [[Troubleshooting]] — Common issues and solutions
- [[Contributing]] — How to contribute
- [[Security]] — Security policy