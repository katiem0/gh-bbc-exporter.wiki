# Export Command

The `export` command exports a repository from Bitbucket Cloud and creates a local migration archive.

## Export Format

The exporter creates a directory or archive with the following structure:

```text
bitbucket-export-YYYYMMDD-HHMMSS/
├── schema.json
├── repositories_000001.json
├── users_000001.json
├── organizations_000001.json
├── pull_requests_000001.json
├── issue_comments_000001.json
├── pull_request_review_comments_000001.json
├── pull_request_review_threads_000001.json
├── pull_request_reviews_000001.json
└── repositories/
    └── <workspace>/
        └── <repository>.git/
            ├── objects/
            ├── refs/
            └── info/
                ├── nwo
                └── last-sync
```

## Usage

```sh
gh bbc-exporter export [flags]
```

## Flags

| Flag | Short | Description | Default |
|------|-------|-------------|---------|
| `--bbc-api-url` | `-a` | Bitbucket API to use | `https://api.bitbucket.org/2.0` |
| `--access-token` | `-t` | Bitbucket workspace access token (env: `BITBUCKET_ACCESS_TOKEN`) | |
| `--api-token` | | Bitbucket API token (env: `BITBUCKET_API_TOKEN`) | |
| `--email` | `-e` | Atlassian account email (env: `BITBUCKET_EMAIL`) | |
| `--user` | `-u` | Bitbucket username (env: `BITBUCKET_USERNAME`) | |
| `--app-password` | `-p` | Bitbucket app password (env: `BITBUCKET_APP_PASSWORD`) | |
| `--workspace` | `-w` | Bitbucket workspace name **(required)** | |
| `--repo` | `-r` | Repository to export **(required)** | |
| `--temp-dir` | | Temporary directory for cloning (env: `BITBUCKET_TEMP_DIR`) | |
| `--output` | `-o` | Output directory | `./bitbucket-export-TIMESTAMP` |
| `--open-prs-only` | | Export only open pull requests | `false` |
| `--prs-from-date` | | Export PRs from date (format: `YYYY-MM-DD`) | |
| `--skip-commit-lookup` | | Skip Bitbucket API commit SHA lookups | `false` |
| `--debug` | `-d` | Enable debug logging | `false` |

## Examples

```sh
# Export using API token with email (recommended)
gh bbc-exporter export -w your-workspace -r your-repo --api-token your-api-token --email your-email@example.com

# Export using workspace access token
gh bbc-exporter export -w your-workspace -r your-repo -t your-workspace-token

# Export using basic authentication (deprecated)
gh bbc-exporter export -w your-workspace -r your-repo -u your-username -p your-app-password

# Export only open pull requests
gh bbc-exporter export -w your-workspace -r your-repo -t your-token --open-prs-only

# Export pull requests from a specific date
gh bbc-exporter export -w your-workspace -r your-repo -t your-token --prs-from-date 2024-01-01
```