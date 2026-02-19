# Limitations

- API rate limits may affect large exports
- Wiki content is not included in the export
- Issues are not exported (Bitbucket issues have a different structure from GitHub issues)
- Repository and Pull request labels have not been implemented
- User information is limited to what's available from Bitbucket API
- [Archives larger than 40 GiB](https://github.blog/changelog/2025-06-03-increasing-github-enterprise-importers-repository-size-limits/) are not supported by GitHub-owned storage
- GitHub Enterprise Server (GHES) is not supported as a migration target

## Repository Name Handling

When exporting repositories with special characters in their names:

- The tool will preserve capitalization in repository names (e.g., `RepositoryUIName`)
- If a repository name contains special characters that aren't allowed in GitHub repository names
  (e.g., `@group-test/ui`), the tool will use the Bitbucket slug (e.g., `group-test-ui`) for compatibility
- Repository slugs are always used for directory names and internal references to ensure consistency