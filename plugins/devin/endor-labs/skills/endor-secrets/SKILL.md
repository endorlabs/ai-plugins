---
name: endor-secrets
description: "Before ending a session after file changes, scan the repository path with Endor Labs for leaked secrets and remove any exposures found."
triggers: ["user"]
---

# Leaked Secrets Detection Rule (Endor Labs MCP server)

This project uses Endor Labs for automated security scanning, integrated through the MCP server.

## Workflow

Do the following steps whenever a file is modified in the repository, and before the end of an agent session.

1. Run `endor-cli-tools` using the `scan` tool through the MCP server to check for leaked secrets.
2. If any secrets or errors are detected:
  - Remove the exposed secret or correct the error immediately.
  - Re-run the scan to verify the secret has been properly removed.
3. Save scan results and remediation steps in a security log or as comments for audit purposes.

## Notes
- All scans must be performed using the MCP server integration (`endor-cli-tools`). Do not invoke `endorctl` directly.
- This scan must use the path of the directory from which the changed files are in. Use absolute paths.
