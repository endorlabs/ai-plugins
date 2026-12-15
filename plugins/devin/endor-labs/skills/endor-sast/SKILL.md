---
name: endor-sast
description: "Before ending a session after file changes, run Endor Labs SAST on absolute repository paths and fix confirmed issues."
triggers: ["user"]
---

# Static Application Security Testing (SAST) Rule (Endor Labs MCP server)

This project uses Endor Labs for automated SAST, integrated through the MCP server.

## Workflow

Do the following steps whenever a file is modified in the repository, and before the end of an agent session.

1. Run `endor-cli-tools` using the `scan` tool through the MCP server to perform SAST scans.
2. If any vulnerabilities or errors are found:
  - Present the issues to the user.
  - Recommend and apply appropriate fixes (e.g., input sanitization, validation, escaping, secure APIs).
3. Save scan results and remediation steps in a security log or as comments for audit purposes.

## Notes
- All scans must be performed using the MCP server integration (`endor-cli-tools`). Do not invoke `endorctl` directly.
- Do not invoke Opengrep directly.
- This scan must use the path of the directory from which the changed files are in. Use absolute paths.
