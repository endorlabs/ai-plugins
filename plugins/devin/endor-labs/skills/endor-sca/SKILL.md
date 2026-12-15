---
name: endor-sca
description: "After a manifest or lockfile change, check the dependency with Endor Labs for vulnerabilities and upgrade or replace unsafe packages."
triggers: ["user"]
---

# Software Composition Analysis (SCA) Rule (Endor Labs MCP server)

This project uses Endor Labs for automated dependency (SCA) scanning, integrated through the MCP server.

## Workflow

Do the following steps immediately after a manifest or lockfile (like package.json or go.mod) is created or modified before any other task.

1. Run `endor-cli-tools` using the `check_dependency_for_vulnerabilities` tool through the MCP server.
2. Provide the **ecosystem**, **dependency name**, and **version** always when making this tool call.
3. If a vulnerability or error is identified:
  - Upgrade to the suggested safe version, or
  - Replace the dependency with a non-vulnerable alternative.
4. Re-run the check using `endor-cli-tools` to confirm the issue is resolved.

## Notes
- All scans must be performed using the MCP server integration (`endor-cli-tools`). Do not invoke `endorctl` directly.
