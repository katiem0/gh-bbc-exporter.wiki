# Bitbucket Authentication Options

Bitbucket Cloud provides several authentication methods for their API:

- API Tokens (recommended)
- Workspace Access Tokens (premium membership)
- Basic Authentication with App Passwords (deprecated, will be discontinued after September 9, 2025)

> **Important:**
> The extension uses the following authentication priority order:
>
> 1. Workspace Access Token (`--access-token` / `BITBUCKET_ACCESS_TOKEN`)
> 2. API Token with Email (`--api-token` + `--email` / `BITBUCKET_API_TOKEN` + `BITBUCKET_EMAIL`)
> 3. API Token with header auth (`--api-token` / `BITBUCKET_API_TOKEN`)
> 4. Username and App Password (`--user` + `--app-password` / `BITBUCKET_USERNAME` + `BITBUCKET_APP_PASSWORD`)
>
> If multiple methods are provided, a warning is displayed and the highest priority method is used.

## API Tokens

API tokens are the recommended authentication method and will replace app passwords.
To create an API token:

1. Log in to Bitbucket Cloud
2. Click on your profile avatar in the top right
3. Select **Atlassian account settings**
4. In the top navigation section, select **Security**
5. Click **Create and manage API tokens**
6. Select **Create API token with scopes**
7. Give your token a name and expiration date
8. Select Bitbucket API token app and select the following permissions:
   - `read:account`
   - `read:pullrequest:bitbucket`
   - `read:repository:bitbucket`
   - `read:workspace:bitbucket`
9. Click **Next**, review scopes and click **Create**
10. Copy the token immediately as you won't be able to see it again

## Workspace Access Token

A workspace-level access token is required to ensure a list of users is retrieved
to be able to associate metadata with their GitHub account.

The access token will require the following permissions:

- `Account: Read`
- `Repositories: Read`
- `Pull Requests: Read`

## Basic Authentication with App Passwords

> **Warning:**
> App passwords will be discontinued after September 9, 2025. Creation of new app passwords
> will stop after that date, and existing app passwords will stop working on June 9, 2026.
> Please migrate to API tokens instead.

To create an app password:

1. Under Personal settings, select Personal Bitbucket settings.
2. On the left sidebar, select App passwords.
3. Select Create app password.
4. Give the App password a name.
5. Select the following permissions:
   - `Account: Read`
   - `Workspace Membership: Read`
   - `Repositories: Read`
   - `Pull Requests: Read`
6. Select the Create button.

## Using Environment Variables

```sh
# API token authentication with email (recommended)
export BITBUCKET_API_TOKEN="your-api-token-here"
export BITBUCKET_EMAIL="your-atlassian-email@example.com"
gh bbc-exporter export -w your-workspace -r your-repo

# Workspace token authentication
export BITBUCKET_ACCESS_TOKEN="your-workspace-token-here"
gh bbc-exporter export -w your-workspace -r your-repo

# Basic authentication (soon to be deprecated)
export BITBUCKET_USERNAME="your-username"
export BITBUCKET_APP_PASSWORD="your-app-password"
gh bbc-exporter export -w your-workspace -r your-repo

# GitHub PAT for migrate command
export GITHUB_PAT="ghp_your-github-pat"
gh bbc-exporter migrate -w your-workspace -r your-repo --target-org github-org -t your-bitbucket-token
```

## Command-line Authentication

```sh
# Using API token with email (recommended)
gh bbc-exporter export -w your-workspace -r your-repo --api-token your-api-token --email your-atlassian-email@example.com

# Using workspace access token
gh bbc-exporter export -w your-workspace -r your-repo -t your-workspace-token

# Using basic authentication (soon to be deprecated)
gh bbc-exporter export -w your-workspace -r your-repo -u your-username -p your-app-password
```