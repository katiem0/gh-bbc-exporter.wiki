# Migrate Command

The `migrate` command combines export and import into a single operation, exporting from
Bitbucket Cloud and importing directly to GitHub Enterprise Cloud using GitHub-Owned Storage.

## Usage

```sh
gh bbc-exporter migrate [flags]
```

## Flags

All [[Export Command]] flags are available, plus:

| Flag | Description | Default |
|------|-------------|---------|
| `--target-org` | Target GitHub organization **(required)** | |
| `--target-repo` | Target repository name | source repo name |
| `--github-target-pat` | GitHub Personal Access Token (env: `GITHUB_PAT`) | |
| `--target-api-url` | Target API URL | `https://api.github.com` |
| `--target-repo-visibility` | Target repo visibility (`public`, `private`, `internal`) | `private` |

## Examples

```sh
# Migrate repository to GitHub (uses gh CLI authentication by default)
gh bbc-exporter migrate -w bitbucket-workspace -r source-repo \
   --target-org github-org -t your-bitbucket-token

# Migrate with custom target repository name
gh bbc-exporter migrate -w bitbucket-workspace -r source-repo \
   --target-org github-org --target-repo new-repo-name -t your-token

# Migrate with specific visibility
gh bbc-exporter migrate -w bitbucket-workspace -r source-repo \
   --target-org github-org --target-repo-visibility internal \
   -t your-token

# Migrate using explicit GitHub PAT
gh bbc-exporter migrate -w bitbucket-workspace -r source-repo \
   --target-org github-org --github-target-pat ghp_xxxxx \
   -t your-bitbucket-token
```

## Migrating to GitHub Enterprise Cloud with Data Residency

For migrations to a GHE.com instance, use the `--target-api-url` flag:

```sh
gh bbc-exporter migrate -w bitbucket-workspace -r source-repo \
   --target-org github-org \
   --target-api-url https://api.your-slug.ghe.com \
   --github-target-pat ghp_xxxxx \
   -t your-bitbucket-token
```

> **Note:**
> GitHub Enterprise Cloud with data residency (GHE.com) requires the `--target-api-url` flag
> pointing to your instance's API endpoint. The uploads URL is automatically derived from the
> API URL. GitHub Enterprise Server (GHES) is not supported.