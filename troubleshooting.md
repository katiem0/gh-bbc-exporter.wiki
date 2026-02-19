# Troubleshooting

## Common Issues

1. **Authentication Errors**
   Make sure your Bitbucket app password has the necessary permissions to access repositories.

2. **Export Fails with Network Errors**
   Bitbucket API may have rate limits. Try running the export with the `--debug` flag to see
   detailed error messages.

3. **Empty Repository Export**
   If the repository can't be cloned, the exporter creates an empty repository structure.
   Check that the repository exists and is accessible.

4. **Migration Fails in GitHub Enterprise Importer**
   Check the error logging repository that's created during migration for detailed
   information about any failures.

5. **Export Fails Due to Ambiguous Git References**
   If your repository has branches or tags with names that are exactly 40
   hexadecimal characters, the export will fail. Rename the problematic branches/tags
   in Bitbucket to use non-ambiguous names and re-run the export.

6. **GitHub CLI Authentication Issues**
   If using `gh` CLI authentication and you receive
   `GraphQL: <user> does not have the correct permissions to execute`, see
   [`gh auth login`](https://cli.github.com/manual/gh_auth_login) for details on `--scopes`.